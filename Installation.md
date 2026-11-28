# Installation

## Requirements

- aaPanel 7+ with Nginx
- Mosquitto 2.x (installed automatically on Debian/Ubuntu/RHEL family)
- EMQX: at least 1–2 GB RAM
- MySQL actions: MySQL 5.7+ / MariaDB 10.3+

## Install from release (recommended)

1. Download `mqtt_manager.zip` from the [latest release](https://github.com/webtechbilisim/aapanel-mqtt-manager/releases/latest).
2. aaPanel → **App Store** → **Import plugin** → select the zip.
3. Open **MQTT Manager**, then **TLS & WSS** → enable `mqtts://` with one of your site certificates.
4. Allow TCP **8883** in your cloud provider's firewall / security group.

## Manual install

Copy the `mqtt_manager/` folder to `/www/server/panel/plugin/mqtt_manager/` and run:

```bash
bash install.sh install
```

## First steps after install

1. Pick a broker on the **Broker** tab (Mosquitto is the default).
2. Create your first device on the **Devices** tab — credentials are shown once; save them.
3. (Optional) Create a MySQL database on the **Database** tab.
4. Enable TLS on **TLS & WSS** and open port 8883 in your firewall.
5. Run the built-in self-test to verify everything:

```bash
/www/server/panel/pyenv/bin/python /www/server/panel/plugin/mqtt_manager/selftest.py
```

## Uninstall

Runtime data is kept in `/www/server/mqtt_manager/` (config, database, passwd, acl, certs, logs) so devices are not lost. Remove the plugin folder to uninstall; re-running `install.sh` reuses the existing data.

## Next

- [Devices](Devices)
- [TLS & WSS](TLS-and-WSS)