# mtu-probe

> Find the hop that eats your large packets and never says so.

**Status:** 🚧 In development

## Overview

Find the effective path MTU to a target by binary search over the don't-fragment bit, catching the tunnel that silently blackholes large packets.

## Features

- Binary search on payload size with DF set, converging on the real path MTU
- Distinguishes a proper "fragmentation needed" ICMP reply from a silent black hole
- ICMP and UDP probe modes, for paths where echo requests are filtered
- IPv4 and IPv6, reporting the discovered MTU against the local interface MTU
- Per-hop mode walks the TTL to locate where the ceiling actually drops
- Prints the TCP MSS clamp value implied by the result, ready to configure

## Stack

Go + golang.org/x/net/ipv4, golang.org/x/net/ipv6, golang.org/x/net/icmp, cobra.

## Usage

```bash
sudo mtu-probe 203.0.113.10 --proto udp --low 576 --high 9000 --per-hop
```

## License

MIT
