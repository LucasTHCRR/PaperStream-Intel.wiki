# ProxyShield integration

[ProxyShield](https://modrinth.com/plugin/proxyshield) uses the service from version 3.1.0 on, without
any setup.

- **Provider:** `paperstream` is the first entry under `api.providers`, no key.
- **Network feed:** `detection.network-data.source` points at `/feed/asn-feed.tsv.gz`. Home and mobile
  networks are recognised without a request per player.
- **Relay lists:** `lists.operator-relays: true` adds `/feed/operators.txt` to the downloaded lists. A hit
  refuses the player at once.
- **Fast admit:** `detection.network-data.fast-admit: auto` skips provider lookups for home networks while
  many players join at once.
- **Reporting:** off by default.

```yaml
reporting:
  enabled: false        # true shares refused addresses with a random install id
  interval-minutes: 10
```

`/proxyshield reporting` shows the state, `/proxyshield reporting forget` deletes everything that was sent.
