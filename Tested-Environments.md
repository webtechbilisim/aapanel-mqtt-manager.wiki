# Tested Environments

aaPanel's internal APIs change between versions, so this list is filled from real-world reports. Running the plugin? Please [send a compatibility report](https://github.com/webtechbilisim/aapanel-mqtt-manager/issues/new?template=compatibility_report.yml).

Self-test (prints a table ready to paste into a report):

```bash
/www/server/panel/pyenv/bin/python /www/server/panel/plugin/mqtt_manager/selftest.py
```

| Plugin | aaPanel | OS | Broker | Result |
|---|---|---|---|---|
| 0.2.2 | 8.0.8 | Ubuntu 24.04 (arm64), MariaDB 10.11 | Mosquitto 2.0.18 | ✅ all features except EMQX |
| 0.2.0–0.2.1 | any | any | Mosquitto | ❌ passwords rejected, fixed in 0.2.2 |

Legend: ✅ works · ⚠️ works with issues · ❌ broken

See [docs/testing.md](https://github.com/webtechbilisim/aapanel-mqtt-manager/blob/main/docs/testing.md).