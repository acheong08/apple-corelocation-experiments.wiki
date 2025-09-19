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

We got an idea: Maybe the pattern of requests tell us something about the live state of the user. To do this, I was to train a machine learning model based on DNS requests. To do this, we also needed to label timestamps on the phone being recorded.