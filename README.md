# BananaBit Server

Standalone Node/Express backend for [BananaBit](https://github.com/shdwkillz/banana-bitpay-site).

- Serves the static frontend when placed inside the full-stack repo (`../index.html`) or when `public/index.html` exists.
- Otherwise runs API-only with health/config/BitPay invoice endpoints.

## Endpoints

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/health` | Server status |
| `GET` | `/api/config` | Safe public config (no secrets) |
| `POST` | `/api/bitpay/invoice` | Create a real BitPay invoice (requires `BITPAY_API_TOKEN`) |
| `POST` | `/api/bitpay/webhook` | Webhook receiver stub (verify signatures in production) |
| `POST` | `/api/validate-address` | Validate a Bitcoin address |

## Local

```bash
npm install
cp .env.example .env
# Edit .env and set BITPAY_API_TOKEN
npm start
```

## Deploy (one-click)

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/shdwkillz/banana-bitpay-server)

- **Render** (free tier available): Import this repo into Render — `render.yaml` configures the service automatically. Add `BITPAY_API_TOKEN` and `PUBLIC_BASE_URL` in the Render dashboard.
- **Fly.io**: `fly launch` (uses `fly.toml`), then `fly secrets set BITPAY_API_TOKEN=... PUBLIC_BASE_URL=...`.
- **Docker**: `docker build -t banana-bitpay-server . && docker run -p 3000:3000 --env-file .env banana-bitpay-server`.

> **Security:** Never commit `.env` or expose `BITPAY_API_TOKEN` to the browser. For production, verify BitPay webhook signatures and persist order state.

## License

[MIT](LICENSE) © 2026 BananaBit Contributors
