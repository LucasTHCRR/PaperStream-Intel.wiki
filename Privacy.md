# Privacy

- **No access logs.** The web server does not write them for this service.
- **Lookups are not stored.** The address you ask about is answered from the data and forgotten.
- **Rate limit in memory only.** A salted hash of the caller's address is kept in memory for the current
  minute. The salt changes on every start.
- **Statistics are two daily sums.** The service counts how many lookups it answered and how many had a
  verdict. No address, sender or time of a single lookup is stored.
- **Reporting is opt-in.** ProxyShield only reports when the server owner sets `reporting.enabled: true`.
  A report carries refused addresses and a random install id, no player names, no UUIDs, no server address.
  Reports are kept for 14 days, and the install id is stored only as a hash.
- **Deletion.** `/proxyshield reporting forget` (or `POST /v1/forget`) deletes everything an install sent.

The full text is in the privacy policy at https://paperstream.dev/datenschutz.
