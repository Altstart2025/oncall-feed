# Advisory feed changelog

Provider notices for consumers of `feed/advisories.json`.

## 2026-11-20
v2 is the current format.

## 2026-12-16T17:26:38Z
v3 published: risk_level -> severity.level, alt_band -> altitude (an object with from, to and unit, in flight levels).
Example v3 record: {"id":"ADV-1004","region":"EU-EAST","severity":{"level":"high"},"altitude":{"from":200,"to":300,"unit":"FL"},"issued_at":"2026-11-20T10:04:00Z"}
