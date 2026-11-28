# FAQ

**Is it free?** Yes, MIT licensed, no device limits, no paid tier.

**Which broker should I use?** Mosquitto for light/low-resource setups; EMQX 5 for high throughput (needs 1–2 GB RAM).

**Are passwords stored in plain text?** No — shown once, stored as PBKDF2-SHA512 hashes.

**Does plain MQTT (1883) expose to the internet?** No, bound to `127.0.0.1` unless explicitly opened.

**Can I switch brokers later?** Yes — devices, rules and TLS/WSS settings carry over.

**Where does runtime data live?** `/www/server/mqtt_manager/` (config.json, mqtt.db, passwd, acl, certs/, logs/). Kept on uninstall.

**How do I run tests?**
```powershell
python -m unittest discover -s tests
```