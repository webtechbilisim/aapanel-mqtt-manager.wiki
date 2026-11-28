# Brokers: Mosquitto vs EMQX

Switchable from the **Broker** tab. Devices, rules and TLS/WSS settings carry over.

| | Mosquitto | EMQX 5 |
|---|---|---|
| Footprint | Light | Heavier (1–2 GB RAM) |
| Throughput | Moderate | High |
| Default | ✅ | |
| Install | Automatic on Debian/Ubuntu/RHEL | Via `emqx_install.sh` from official repo |
| Dashboard | No | Local only |

## Notes

- With EMQX, authentication and ACL checks go to a token-protected HTTP endpoint on `127.0.0.1`.
- Devices cannot log in while the monitor service is stopped (systemd restarts it automatically).
- Permission changes apply within one minute due to EMQX authorization cache.
- EMQX settings in `emqx.conf` override dashboard changes.