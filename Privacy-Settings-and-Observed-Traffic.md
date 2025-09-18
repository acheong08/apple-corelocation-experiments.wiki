
### So what is collected?

Lets start off with what Apple claims.

> **_Routing & Traffic_**: While you are in **transit** (for example, walking or driving), your iPhone will periodically send **GPS data, travel speed and direction, and barometric pressure** information in an anonymous and encrypted form to Apple... Additionally, when you **open an app** near a **point of interest** (for example, a business or park) your iPhone will send **location data** in an **anonymous and encrypted** form...
>
> **_Apple Pay Merchant Identification_**: Your iPhone will use your **current location** to help provide more accurate **merchant names** when you use your physical Apple Card.
>
> **_Improve Maps_**: Apple will collect the GPS coordinates obtained through the **Significant Locations** feature on your device and correlate them with the **street address associated with your Apple Account**... Your iOS, iPadOS, or visionOS device will also periodically send **locations of where and when you launched apps**, including the **name of the apps**, in an anonymous and encrypted form to Apple in order to improve Maps and other Apple location-based products and services.

So in summary, GPS location, transaction information from NFC, your street address even if not present, and when & where apps were launched. While this isn't great, the fact that it is "anonymous", "encrypted", and periodic should hopefully make traffic impossible to tie to an identity.

Of course words mean nothing without data. Lets make use of the reverse engineering and decode what Apple is sending off.

### Data Collection and Analysis

To analyze Apple's location service traffic, I intercepted HTTPS requests from an iPhone running IOS 18.6.2 with default settings over the course of 7 days using `mitmproxy`'s WireGuard mode. The device was used as a normal daily driver (apps opened, routes walked, payments made).

`mitmweb --web-host 100.64.0.7 --mode wireguard --set allow_hosts="mitm\.it|.*\.ls\.apple\.com|gs-loc\.apple\.com" --listen-host 167.99.85.207 -w apple.flow --set view_filter="mitm\.it|.*\.ls\.apple\.com|gs-loc\.apple\.com"`

Efforts were made to ensure only traffic for location services were captured and to prevent decryption of irrelevant data.

### Routing & Traffic

The primary endpoints associated with this setting are:

1. `https://gsp10-ssl.apple.com/pds/pd`. Contains a large array of a structure containing GPS coordinates, timestamps, and other sensor measurements.

2. `https://gsp10-ssl.apple.com/au`. Contains a list of app bundle identifiers, GPS coordinates, and timestamps

- Between 3 and 4 requests were observed per day varying from 1.5kb to 124kb in size, directly corresponding to the number of steps taken since the previous request
- The GPS locations are highly accurate and not obfuscated with technology like differential privacy. I could spot the exact table I sat at events and the general room I stayed in.
- Requests to the 2 endpoints are usually made within milliseconds of each other.

Data is collected, aggregated, and sent in batches, tying lots of unique data points together.

<img src="https://r2.duti.dev/blog/images/pds-transit-map.png" width="400" alt="Map of me walking home after an event"> <img src="https://r2.duti.dev/blog/images/au-app-map.png" width="500" alt="Map of open app locations"><img src="https://r2.duti.dev/blog/images/pds-raw-request.png" width="400" alt="Screenshot of raw request showing fingerprintable information">

The map shows just a single request, really visualizing how densely the points are packed.

The requests also include device fingerprints (locale, OS version) and a unique UUID.

In terms of timing, requests tend to be sent while the phone is plugged in and idle. Oddly, requests also occur to be triggered when the alarm goes off.

> TODO: Get a rooted phone and ripgrep through where that ID may be stored to be tied back to request

### Apple Pay Merchant Information

The only associated endpoint is `https://gsp-ssl.ls.apple.com/dispatcher.arpc`

Decoded data from a collected request:

```json
"6": {
  "card_type": "MasterCard",
  "currency": "EUR",
  "16": 1,
  "17": "8D0DDB68-0C2D-4A39-AD20-77454B02D876",
  "18": 0,
  "merchant": "2TL BRUSSEL - NOORD",
  "21": "",
  "timestamp": 4739811754110877696,
  "8": 0,
  "9": 1
}
```

- Card provider
- Currency
- Transaction ID
- Merchant name
- Timestamp

  Surprisingly, disabling the toggle only stops **uploading** the data - not **collection**. Data is stored locally until you re-enable the setting, at which point it’s uploaded.
  In this case, the timestamp (4739811754110877696 → Aug 30, 2025) is from a week before September 6th when this request was observed. All analytics settings were turned off at the time.

### Improve Maps & iPhone Analytics

Endpoint: `https://gsp64-ssl.ls.apple.com/hvr/v3/use`

This endpoint doesn’t use protobuf, so decoding is limited to string analysis. Observed payloads include:

- Subsets of open apps (Network extensions like WireGuard, Mullvad, Little Snitch were observed)
- Addresses linked to the Apple account even if not currently nearby. For example, I observed multiple Cardiff addresses despite being in Cambridge. Searching through the phone reveals that they come from the Contacts app.
- IPs and ports the device is connected to
- BSSIDs

With settings disabled, requests are still sent - but reduced to just home location and timestamps.

### <span id="endpoint-summary">Endpoint summary</span>

| Domain                   | Path(s)            | Controlled by Setting                 | Data Sent                                                                                         | Notes                                                                  |
| ------------------------ | ------------------ | ------------------------------------- | ------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `gsp10-ssl.apple.com`    | `/pds/pd`, `/au`   | **Routing & Traffic**                 | GPS coordinates, travel speed, barometric pressure, app launches near POIs                        | Sent continuously; “anonymous” but easily linkable via app/device data |
| `gsp-ssl.ls.apple.com`   | `/dispatcher.arpc` | **Apple Pay Merchant Identification** | Card provider, currency, transaction ID, merchant name, timestamp                                 | Data still collected locally when disabled; uploaded once re-enabled   |
| `gsp64-ssl.ls.apple.com` | `/hvr/v3/use`      | **Improve Maps & iPhone Analytics**   | Open apps (esp. network tools), Apple account–linked addresses, IPs and ports, BSSIDs, timestamps | Requests persist even when disabled, but with reduced detail           |
| `gsp10-ssl.apple.com`    | `/hcy/pbcwloc`     | **Improve Location Services**         | Nearby BSSIDs, cell provider, location, movement/activity                                         | Passive Wi-Fi/cell scanning; builds Apple’s positioning database       |

### When and where is location data collected?

Apple’s terms use vague phrases like _“in transit”_ and _“points of interest.”_ In practice, these cover nearly all daily activity:

- **Transit** applies whenever your phone is moving - whether you’re walking, cycling, or driving.
- **Points of interest** applies whenever you stop somewhere with a map label - your home, workplace, shops, restaurants, and so on.

The result is that your iPhone sends location data whether you’re moving or standing still - essentially **all the time**. During testing, I saw logs for every commute, every stop at a shop or restaurant, and every app I opened throughout the week.

### Cross-request correlation and deanonymization

Apple’s traffic is highly susceptible to correlation across requests. Analytics data is usually sent in batches by background daemons, which means requests often share near-identical timestamps. For example, `/pds/pd` and `/au` are almost always transmitted within milliseconds of each other, and their GPS coordinates and timestamps can be matched to link app usage with a specific route.

Beyond timing, every request carries device fingerprints - locale, iOS version, user agent, and IP address. Combined with the set of installed apps (which Apple already knows for each account), these details form a unique device profile. Even if Apple labels traffic as _“anonymous,”_ the mix of app usage, device metadata, and network identifiers makes it straightforward to connect requests back to an individual user.


> **TODO**:
>
> - Cross service correlation: Other Apple system services, possibly authenticated, are sent from the same IP address and may contain information that could be matched to the "anonymous" data.
> - App uniqueness: Poll on app-install combinations to demonstrate how uniquely idenntifying they are within a given population or IP range.
> - Perspective of a network adversary: How much can an ISP glean from use the traffic patterns and sizes. Train a ML model. (DEAD! ML model doesn't work for motion activity due to batching and delays. Instead, we can tell _how much_ a user has moved)
> - Match paths together based on start/end points for a multi-day movement report
