# UsbShare Relay Server

TCP Relay for USB/IP over TLS:
- **Port 8443 (TLS)** → Clients (Hızlı Destek / Müşteri)
- **Port 57341 (TCP)** → Technicians (UsbShare Client)

## Deploy on Railway

1. Fork this repo
2. Railway.app → New Project → Deploy from GitHub
3. Select this repo → Deploy
4. Settings → Domains → Generate Domain
5. Settings → Networking → Enable Public Networking

## Connection Info

After deploy, your domain will be like: `xxx.up.railway.app`

| Role | Protocol | Address |
|------|----------|---------|
| **Müşteri (Hızlı Destek)** | TLS | `tcp://xxx.up.railway.app:8443` |
| **Teknisyen (UsbShare)** | TCP | `tcp://xxx.up.railway.app:57341` |

## Local Test

```bash
docker build -t usbshare-relay .
docker run -d -p 8443:8443 -p 57341:57341 usbshare-relay

# Test TLS client
openssl s_client -connect localhost:8443 -quiet

# Test TCP technician
nc -v localhost 57341
```

## Architecture

```
Client (TLS:8443) ←→ Relay ←→ Technician (TCP:57341)
     │                    │                    │
  HizliDestek.exe     socat/relay         UsbShare.exe
  (usbipd-win)                            (usbip-win2)
```

## Security Notes

- Self-signed cert (clients connect with `verify=0` - TOFU)
- For production: Add real cert via Railway custom domain + Let's Encrypt
- Pairing codes (6-digit) authenticate sessions