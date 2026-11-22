# API reference

Base URL: `https://intel.paperstream.dev`. Answers are JSON, CORS is open (`Access-Control-Allow-Origin: *`),
so a website can call the service directly.

## Look up an address

```
GET /v1/ip/{ip}
GET /v1/me          # the address that asks
```

```bash
curl https://intel.paperstream.dev/v1/ip/185.220.101.1
```

```json
{"ip":"185.220.101.1","country":"DE","asn":60729,"network":"hosting",
 "vpn":false,"proxy":false,"tor":true,"hosting":true,"seen_by":0,"community":false}
```

| Field | Meaning |
|---|---|
| `network` | `end_user` (home or mobile network), `hosting`, `no_users` (nobody was measured there, reported but not called hosting), `unknown` or `private` |
| `vpn` | The address is on a VPN list or in the relay list a VPN operator publishes |
| `proxy` | The address is on an open proxy list |
| `tor` | The address is a Tor exit node |
| `hosting` | The network is hosting-like in the feed, or the address is in a datacenter list |
| `country`, `asn` | From the network feed |
| `seen_by` | How many ProxyShield servers reported the address in the last 14 days |
| `community` | `true` from 3 different servers |

Private and reserved addresses answer `"network":"private"` with every flag `false`.

Status codes: `200`, `422` for something that is not an IP address, `429` when the limit is reached.

## Numbers

```
GET /v1/stats?days=7
GET /v1/stats/daily?days=30
```

`/v1/stats` returns the totals of answered lookups for the last `days` days (without `days` for all time)
and the size of every dataset:

```json
{"answered":{"requests":1234,"flagged":210,"since":"2026-11-22","days":7},
 "feed_built":"2026-11-22","feed_ranges":500337,"vpn_ranges":11085,
 "datacenter_ranges":40997,"tor_ranges":608,"proxy_ranges":1526,
 "operators":{"mullvad":1118,"ivpn":88,"nord":6890,"pia":1600},"reported_addresses":0}
```

`/v1/stats/daily` returns one row per day, zero days included:

```json
[{"date":"2026-11-21","requests":0,"flagged":0},{"date":"2026-11-22","requests":12,"flagged":3}]
```

`flagged` counts answers with a VPN, proxy, Tor or hosting verdict or a community report.

## Data files

```
GET /feed/asn-feed.tsv.gz    network feed for offline use
GET /feed/operators.txt      relay addresses the VPN operators publish, one per line
```

The feed has one range per line, tab separated: first address as a number, last address as a number,
class, country, ASN, IP version. Classes: `E` end-user network, `H` hosting-like, `N` nobody measured,
`S` small access network. Both files support conditional requests (`ETag`).

## Health

```
GET /healthz   # 200 {"ok":true,...}, or 503 with the files that are older than 48 hours
GET /health    # 200 while the process runs
```

## Reporting (opt-in, used by ProxyShield)

```
POST /v1/report   {"install":"<32-64 hex>","ips":["203.0.113.9", ...]}   # up to 200 addresses
POST /v1/forget   {"install":"<id>"}                                      # deletes everything this install sent
```

Limits: 30 reports a minute per sender and 2000 addresses a day per install id. Invalid addresses are
dropped, private ones too. See [Privacy](Privacy).

## Limits

600 lookups a minute per address, answered with `429` and `Retry-After`. Cache answers on your side and use
the offline feed for bulk work.
