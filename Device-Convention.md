# Device Convention

- Username = Client ID
- Default permission: `readwrite devices/<name>/#`
- Last Will: `devices/<name>/status` = `offline` (retained); publish `online` after connecting
- Every message under `devices/<name>/...` updates "last seen" (reliable, because the ACL only lets that device write there)