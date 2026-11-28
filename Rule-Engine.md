# Rule Engine

A rule = **topic filter** + **conditions** on JSON fields + **actions**.

## Conditions

JSON field conditions such as `temperature > 30` or `data.state == open`.

## Actions

- `mysql`: store the message; extra columns can be extracted from JSON paths. Tables and columns are created automatically.
- `webhook`: HTTP POST with JSON body, retries, `X-MQTT-Signature: sha256=…` when a secret is set (HMAC-signed).
- `republish`: templated topic / payload (`alerts/{device}`, `{json.temperature}`).
- `alert`: notification with cooldown.

## Tooling

- Dry-run tester in the rule editor.
- Per-rule match / error statistics.
- Rate limit and loop protection.