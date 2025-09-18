## ARPC

Apple relies on a custom RPC format known as **ARPC**. Unlike typical self-describing formats, ARPC does not embed enough information to fully decode requests and responses on its own.

A standard **request** has the following structure:

| Field          | Size     | Type          | Description                   |
| -------------- | -------- | ------------- | ----------------------------- |
| Version        | 2 bytes  | uint16        | Protocol version              |
| Locale         | variable | pascal string | Locale string                 |
| AppIdentifier  | variable | pascal string | Application identifier string |
| OsVersion      | variable | pascal string | OS version string             |
| FunctionId     | 4 bytes  | uint32        | Function ID                   |
| Payload Length | 4 bytes  | uint32        | Length of payload             |
| Payload        | variable | bytes         | Payload data                  |

Responses are trickier: they can contain an arbitrary number of fields of unknown sizes. To parse them, one can exploit the fact that the **payload length** encodes the number of bytes from its position to the end of the message. Practically, this means scanning the response with a sliding 4-byte window, checking if each candidate encodes a valid remaining length. If multiple candidates match, the largest valid body size and corresponding header size are chosen.

## Working Out the Protobuf

The payload itself can contain any arbitrary bytes - including encrypted blobs - but in most observed cases it uses **protobuf**. The next challenge is discovering the protobuf definitions.

Tools like [protodump](https://github.com/arkadiyt/protodump) can extract protobuf file descriptors from raw binaries, but they don’t work with Apple’s custom compiler, which converts protobuf definitions directly to Objective-C.

Most of the protobuf decoding logic isn’t located in the `locationd`, `geod`, or `geoanalyticsd` binaries themselves. Instead, it resides in private frameworks inside the dyld cache. To extract them, use [dyld-shared-cache-extractor](https://github.com/keith/dyld-shared-cache-extractor). To fetch the filesystem image for iOS, use [ipsw](https://github.com/blacktop/ipsw):

```sh
ipsw download ipsw --version 18.6.2 --device iPhone15,2
ipsw extract --files --pattern ".*" iPhone15,2_18.6.2_22G100_Restore.ipsw
```

On macOS, the iOS Simulator runs its system binaries natively, which allows attaching `lldb` - but only with SIP (System Integrity Protection) disabled.

```sh
ps aux | grep simruntime | grep locationd   # Find the PID of locationd running within the simulator
sudo lldb -p <pid>                          # Attach to process (requires SIP disabled)
br set -n "-[NSURLSessionTask resume]"      # Set breakpoint on network requests
po [$x0 originalRequest]                    # Inspect request details (e.g. URL)
```

The next step is mapping addresses in **Ghidra**.

To find the base load address, run:

```
image list <binary name, e.g. geoanalyticsd>
```

Then, from the backtrace, take the top frame address that matches your binary. Subtract the base load address to get a file offset, then add `0x100000000` to obtain the virtual address expected by Ghidra.

Example:

```
p/x 0x1048ddda0 - 0x1048d4000 = 0x9da0
p/x 0x100000000 + 0x9da0      = 0x100009da0
```

Finally, in Ghidra:
`Navigation > Go To` → paste the calculated address.

<img alt="Screenshot of decompiled C for wloc protobuf" src="https://r2.duti.dev/blog/images/reversed-wloc-protoc.png" style="max-height: 40rem;"/>

Using the index numbers and associated symbols, the protobuf definition can then be manually reconstructed. With protobuf definitions in hand, we can now find exactly what data is getting sent off to Apple.

