# Development

## Layout

```
mqtt_manager/                 → on the server: /www/server/panel/plugin/mqtt_manager/
  info.json                   plugin metadata
  install.sh                  install / uninstall
  emqx_install.sh             installs EMQX
  mqtt_manager_main.py        panel class (API) + CLI: init | apply | cleanup
  mqtt_core.py                config/ACL/passwd generation, topic matching, log & event parsing, DB
  rules.py                    rule engine
  emqx.py                     EMQX config + HTTP auth/ACL endpoint
  monitor.py                  systemd service (aapanel-mqtt-monitor)
  notifier.py                 alert delivery
  index.html                  panel UI
tests/                        unit tests (no server required)
build.py                      builds dist/mqtt_manager.zip
```

## Commands

```powershell
python -m unittest discover -s tests
python build.py
```

## Contributing

See [CONTRIBUTING.md](https://github.com/webtechbilisim/aapanel-mqtt-manager/blob/main/CONTRIBUTING.md). Good first issues and help-wanted labels are available; device guides under `docs/` are welcome.