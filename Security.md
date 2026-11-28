# Security

- Anonymous access is off.
- Plain MQTT (1883) bound to `127.0.0.1` unless explicitly opened.
- WebSocket and EMQX dashboard are local only.
- All device-supplied content is escaped in the UI.
- Topic / username validation prevents injection into the ACL file.
- With EMQX, authentication and ACL checks go to a token-protected HTTP endpoint on `127.0.0.1`.
- Every plugin method requires a panel login (no `_check` bypass).
- UI loads no code from external CDNs: MQTT.js and qrcodejs bundled under `static/js` (MIT, see [THIRD_PARTY.md](https://github.com/webtechbilisim/aapanel-mqtt-manager/blob/main/mqtt_manager/static/js/THIRD_PARTY.md)).

Report vulnerabilities privately — see [SECURITY.md](https://github.com/webtechbilisim/aapanel-mqtt-manager/blob/main/SECURITY.md).