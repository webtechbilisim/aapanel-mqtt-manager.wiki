# Devices

## Device convention

- **Username = Client ID**
- Default permission: `readwrite devices/<name>/#`
- Last Will: `devices/<name>/status` = `offline` (retained); publish `online` after connecting
- Every message under `devices/<name>/...` updates "last seen" (reliable, because the ACL only lets that device write there)

## Adding a device

"Add device" generates credentials, allowed topics and a QR code with the connection details. **Passwords are shown once** and stored as PBKDF2-SHA512 hashes — save them immediately.

## Operations

- Add / edit / disable / delete
- Password reset
- Per-device topic ACL
- Online status, last seen, IP

## Step-by-step ESP32 guide

- [English](https://github.com/webtechbilisim/aapanel-mqtt-manager/blob/main/docs/esp32-setup-guide.md)
- [Türkçe](https://github.com/webtechbilisim/aapanel-mqtt-manager/blob/main/docs/esp32-kurulum-rehberi.md)