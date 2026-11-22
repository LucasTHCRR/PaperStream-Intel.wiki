# Data sources

Everything is rebuilt nightly by `refresh.py`. When a source fails the previous file stays in place, and a
source that returns suspiciously little is ignored.

| Data | Source | License |
|---|---|---|
| Network feed (country, ASN, network type) | iptoasn.com and APNIC aspop | public domain, APNIC terms |
| VPN and datacenter ranges | X4BNet/lists_vpn | MIT |
| Tor exit nodes | Tor bulk exit list | public |
| Open proxies | monosans/proxy-list | MIT |
| Relay servers of VPN operators | Mullvad, IVPN, NordVPN and Private Internet Access publish their own server lists | public |
| Sightings | addresses reported by ProxyShield servers | see [Privacy](Privacy) |

If one operator is down during a refresh, its addresses from the last run stay in the list.

## What it cannot see

Residential proxy networks (home connections that sell their address) change all the time and are not
published anywhere. They only show up through reports from servers. A clean answer never proves that
someone is not using a VPN: the service only knows addresses somebody has listed or reported.

## Network classes

APNIC publishes estimates of how many users sit behind each network. Networks with many users are `E`,
hosting-like networks are `H`. `N` means nobody was measured there at all. That is a weak hint and not
proof of hosting, so the service reports it in `network` but does not set `hosting` for it.
