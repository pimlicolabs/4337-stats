# 4337 Stats Dashboard

Source code for [stats.pimlico.io](https://stats.pimlico.io)

## Local development

Copy `.env.example` to `.env` and set `ENVIO_4_URL` to your Envio endpoint, then install dependencies and start the dev server:

```bash
pnpm install
pnpm dev
```

Environment variables are validated in `src/env.js` during build. Set `SKIP_ENV_VALIDATION=1` to skip validation when building without the full environment (for example in Docker).
