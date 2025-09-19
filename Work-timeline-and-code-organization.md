## 2024 (Independent research)

Primary objective was seeing *what* you could pull *from* Apple. Reverse engineered the endpoints, protobufs, and encoding for `https://gs-loc.apple.com/clls/wloc` and `https://gspe85-ssl.ls.apple.com/wifi_request_tile`. Using those as a means to collect massive amounts of data and also discovering the separation between endpoints for China and the rest of the world.

**Code** 

- [Protobuf definitions](https://github.com/acheong08/apple-corelocation-experiments/tree/main/pb)
- [Wrapper for pull endpoints](https://github.com/acheong08/apple-corelocation-experiments/tree/main/lib)
- [CLI for mass downloading worldwide data](https://github.com/acheong08/apple-corelocation-experiments/tree/main/cmd/seedcrawl)
- [Ichnaea compatible API](https://github.com/acheong08/apple-corelocation-experiments/tree/main/cmd/ichnaea)
- [mitmproxy script](https://github.com/acheong08/apple-corelocation-experiments/blob/main/wloc.py) + [backend for location spoofing](https://github.com/acheong08/apple-corelocation-experiments/tree/main/cmd/spoofed)
- [WebUI](https://github.com/acheong08/apple-corelocation-experiments/tree/main/cmd/demo-api) and [CLI](https://github.com/acheong08/apple-corelocation-experiments/tree/main/cmd/wloc) for working with the endpoints

## 2025 (University of Cambridge)

There were 2 research objectives: What data does Apple collect about its users and what do the database update patterns tell us about the environment surrounding an access point.

### Week 1

**Data collection**:

- [Tile sampler](https://github.com/acheong08/apple-corelocation-experiments/tree/main/data-collection/tile-sampler), monitoring 10 groups of 5 adjacent tiles.
- Configuring `mitmproxy` to only intercept and decrypt Apple Location Services requests.
`mitmweb --web-host <internal IP> --mode wireguard --set allow_hosts="mitm\.it|.*\.ls\.apple\.com|gs-loc\.apple\.com" --listen-host <public IP> -w apple.flow --set view_filter="mitm\.it|.*\.ls\.apple\.com|gs-loc\.apple\.com`

**Reverse engineering**:
- [ARPC Protocol](https://github.com/acheong08/apple-corelocation-experiments/blob/main/lib/arpc.go) by [brute forcing header length](https://github.com/acheong08/apple-corelocation-experiments/tree/main/cmd/reverse-parse)

### Week 2

**Failed: Machine Learning**

We got an idea: Maybe the pattern of requests tell us something about the live state of the user. To do this, I was to train a machine learning model based on DNS requests. To do this, we also needed to label timestamps on the phone being recorded. Rather than manually doing everything, my idea was to use iOS Shortcuts.app automation with custom logging. I learnt Swift, got ourselves an iOS developer account, and started writing the app.

_Why this didn't work_:

- Requests were batched
- Seemingly deliberate privacy measures by Apple (noise from other endpoints)
- I'm not great at machine learning and it would've taken too long

Code for shortcut automation logging: https://github.com/acheong08/apple-corelocation-experiments/tree/main/data-collection/ios-shortcut-logger

**Analytics endpoints**

After being able to decode ARPC, I noticed some interesting binary blobs. These turned out to be highly invasive analytics. Further information [here](https://github.com/acheong08/apple-corelocation-experiments/wiki/Privacy-Settings-and-Observed-Traffic).

_Code_:
- Data decoding and visualization for [paths](https://github.com/acheong08/apple-corelocation-experiments/blob/main/data-analysis/pds-map.sh) and [apps](https://github.com/acheong08/apple-corelocation-experiments/blob/main/data-analysis/au-map.sh)

**Update patterns of the location database**

[More info here](https://github.com/acheong08/apple-corelocation-experiments/wiki/Update-patterns-of-Apple's-location-database)

We observe a normal distribution of changes per location and a 1.0 standard deviation of distance changed. We hypothesize that differential privacy measures are used for the oscillation of points but without a ground truth (access point that we control), it is difficult to tell.

Code for visualization can be found [here](https://github.com/acheong08/apple-corelocation-experiments/tree/main/data-analysis/tile-analysis).

An authentication system is used to prevent abuse, not tied to an Apple account. It works by first using reported known access points, and ensuring that a sufficient number of them are within range of what is in the database. Then, without relying on user reported data, multilateration of new access points can be done using stored data alone. For each access point, user reports can then be aggregated to adjust for accuracy. This is why [cmd/fakeloc](https://github.com/acheong08/apple-corelocation-experiments/blob/main/cmd/fakeloc/main.go) did not work - it did not account for expected surrounding APs in the spoofed location.

**User study and local data collection**

One major pain point with mitmproxy is that all data gets sent remotely, and the server decides whether to decrypt them or not. For a larger user study, this is not feasible due to privacy and security concerns. One alternative is to develop a VPN like [Charles Proxy](https://www.charlesproxy.com/) or [Fiddler](https://www.telerik.com/fiddler) that collects everything on device. This was difficult for many reasons, the primary one being the complete lack of documentation and open source examples. However, I did end up getting it working.

[More info here on how the VPN works](https://github.com/acheong08/apple-corelocation-experiments/wiki/iOS-Loopback-VPN-Local-MITM-proxy)

### Week 3

**Continuation of user study**

[User study proposal](https://github.com/acheong08/apple-corelocation-experiments/wiki/%5BWIP%5D-User-Study-Proposal), contains more details on the app flow of data collection and questions asked.

Reference papers:
- [Exploring uninformed consent to privacy policies: A neutralization perspective](https://www.sciencedirect.com/science/article/pii/S0167404825000859)

**Study on de-anonymization**

Rather than dealing with primary data collection and the privacy concerns that come with it, we can simulate using real or synthetic mobility data. More details can be found [on this page](https://github.com/acheong08/apple-corelocation-experiments/wiki/Simulating-iOS-location-services-and-analytics-usage). 

Interesting papers read on topic:
- [Location privacy protection method based on social network platform](https://www.sciencedirect.com/science/article/abs/pii/S0167404825003001):
This paper proposes API hijacking as a means of spoofing location while maintaining the usefulness of location-based services. This can be done through our existing iOS VPN.
- [Quantifying Location Privacy](https://ieeexplore.ieee.org/document/5958033) provides a mathematical framework for formalizing a potential attacker's performance
- [Unique in the Crowd: The privacy bounds of human mobility](https://www.nature.com/articles/srep01376): Exactly what we are looking for: A study on de-anonymizing location traces. Mathematically proves that "the uniqueness of mobility traces decays approximately as the 1/10 power of their resolution". 

## To Do

- Complete user study user interface
- Apply de-anonymization techniques from papers onto simulated Apple data (GeoLife+ dataset)