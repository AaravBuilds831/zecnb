# Deploying ZECNB

Use the Next.js preset on Vercel or a Node.js 24 host with HTTPS. Run `pnpm build` and `pnpm start` for a self-hosted production server. No application database is required. Start with [.env.example](../.env.example) and keep provider secrets in the host’s server-only configuration.

| Setting | Purpose |
| --- | --- |
| `APP_ORIGIN` | Exact HTTPS origin with no trailing slash for public funding. Set a separate exact value per environment. |
| `BSC_RPC_URL`, `BSC_FALLBACK_RPC_URL` | BSC providers for transaction simulation, finalized and historical state. Public defaults may have rate or history limits. |
| `BSC_ARCHIVE_RPC_URL` | Optional server-only BSC archive for historical delivery and purchase checks. Set this to replace the public archive fallbacks. |
| `ONECLICK_API_KEY`, `ZECNB_ENABLE_PUBLIC_FUNDING`, `ZECNB_ENABLE_ZEC_BUYS` | A registered provider key and explicit funding flag enable public funding. The buy flag additionally enables protected purchases. Leave both flags off for simulation. |
| `COINGECKO_PLAN`, `COINGECKO_API_KEY` | Optional matching demo or pro plan credentials. Public discovery uses GeckoTerminal by default. |
| `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN` | Configure both for a shared limiter. Vercel production without Upstash requires the [project firewall rule](integrations.md). |
| `NODE_USE_ENV_PROXY` | Set to `1` in environments that require the Node.js HTTPS proxy. Exclude loopback from proxying for local tests. |

Check [API health](https://zecnb.vercel.app/api/health) for `publicFunding` and `zecBuys`. These flags govern the trading product. Custody requests follow a separate [origin policy](../src/domain/trial-origin.ts) for the production domain and loopback. A custodian deploys a pool and shares its address with invited participants. The `ZECNB_POOL_*` settings belong to the separate multisignature project.

Keep logs free of request bodies, credentials and recovery data. To pause new purchases, turn off the buy flag and redeploy while keeping status tracking available for existing transfers. A deployment rollback cannot undo a broadcast transaction. Preserve the journal and reconcile existing activity before retrying.
