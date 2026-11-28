# Troubleshooting

## Common checks

1. Run the self-test:
   ```bash
   /www/server/panel/pyenv/bin/python /www/server/panel/plugin/mqtt_manager/selftest.py
   ```
2. Confirm the monitor service is running (devices cannot log in with EMQX while it is stopped; systemd restarts it).
3. Check runtime logs under `/www/server/mqtt_manager/logs/`.

## Known limitations / to verify on your panel version

1. **Panel notification channels:** `public.init_msg` and channel objects' `send_msg` / `push_data` signatures vary; check with "Send test alert".
2. **Firewall:** `firewalls.firewalls().AddAcceptPort`; if it fails, open the port manually.
3. **Nginx vhost:** WSS block inserted after `#SSL-END`, or after `server_name` if that marker is missing.
4. **Panel database list:** database created for rules registered in Databases page on a best-effort basis.
5. **EMQX:** tested against documented EMQX 5 config format; `emqx.conf` overrides dashboard changes; permission changes apply within one minute.

## Still stuck?

Open an issue: [Bugs and compatibility reports](https://github.com/webtechbilisim/aapanel-mqtt-manager/issues/new/choose) or ask in [Discussions](https://github.com/webtechbilisim/aapanel-mqtt-manager/discussions).