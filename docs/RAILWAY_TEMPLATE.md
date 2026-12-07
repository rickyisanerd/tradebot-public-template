# Publishing TradeBot as a Railway template

This is the checklist for turning this repo into a one-click **Deploy on Railway**
template, so other people can launch their own copy and you earn Railway
template kickbacks on what their deployments spend.

## 1. Create the template

1. Sign in at [railway.com](https://railway.com) and open **Workspace → Templates → New Template**
   (or, from a working TradeBot project, **Project Settings → Generate Template from Project**).
2. Add one service:
   - **Source:** GitHub repo `rickyisanerd/tradebot-public-template`, branch `main`
     (the repo must be public so deployers can build it).
   - **Name:** `tradebot`
   - Build and start settings come from `railway.json` automatically
     (Railpack build, `uvicorn main:app`, healthcheck on `/health`).
3. **Volume:** add a volume mounted at `/data` so trades and learning weights
   survive redeploys.
4. **Networking:** enable a public HTTP domain (Railway generates one).
5. Add the variables below.

## 2. Template variables

Required ones are what a deployer must fill in before the Deploy button works.
Everything else has a safe default and can be left alone.

| Variable | Default in template | Required | Description shown to deployer |
| --- | --- | --- | --- |
| `DASHBOARD_PASSWORD` | `${{secret(24)}}` | Yes | Password for the dashboard (any username). Auto-generated; copy it from the Variables tab after deploy. |
| `BROKER_MODE` | `demo` | Yes | `demo` (no keys, fake money), `paper` (Alpaca paper), or `live` (real money). Start with demo or paper. |
| `ALPACA_KEY_ID` | *(empty)* | No | Alpaca API key ID. Needed for paper/live. Get one at alpaca.markets. |
| `ALPACA_SECRET_KEY` | *(empty)* | No | Alpaca API secret. Needed for paper/live. |
| `DATA_DIR` | `/data` | Yes | Where SQLite state lives. Keep `/data` to use the attached volume. |
| `AUTO_TRADE_ENABLED` | `false` | Yes | Turn on scheduled trading once you've checked the dashboard. |
| `AUTO_TRADE_INTERVAL_MINUTES` | `30` | No | Minutes between automatic trade cycles. |
| `MAX_TOTAL_CAPITAL` | `500` | No | Most dollars the bot may deploy. |
| `MAX_OPEN_POSITIONS` | `5` | No | Most positions held at once. |
| `STOP_LOSS_PCT` | `0.08` | No | Stop loss per position (0.08 = 8%). |
| `SEC_USER_AGENT` | *(empty)* | No | `AppName your@email` — SEC asks for contact info to use its filing API. |
| `ALPHA_VANTAGE_API_KEY` | *(empty)* | No | Optional, enables the earnings signal. |
| `RESEND_API_KEY` | *(empty)* | No | Optional, enables the daily email report. |
| `REPORT_EMAIL` | *(empty)* | No | Where the daily report goes. |
| `REPORT_DASHBOARD_URL` | `https://${{RAILWAY_PUBLIC_DOMAIN}}/` | No | Link in the email footer. |

`${{secret(24)}}` and `${{RAILWAY_PUBLIC_DOMAIN}}` are Railway template
functions/reference variables, so every deployer gets their own password and URL.
All other settings in `.env.example` keep their code defaults and can be added later.

## 3. Listing details

- **Name:** TradeBot — Self-hosted Stock Trading Bot
- **Short description:** Self-hosted Alpaca trading bot with a web dashboard,
  demo mode, congressional/SEC/earnings signals, and built-in risk limits.
- **Category:** Automation (or Bots)
- **Icon / screenshot:** a screenshot of the dashboard in demo mode.
- **Overview (markdown):** reuse the top of `README.md` and the
  "Not financial advice" note.

## 4. Publish and share

1. Click **Publish** on the template page. It shows up in the marketplace once
   Railway reviews it.
2. Copy the template's deploy URL (`https://railway.com/deploy/<code>`) and replace
   the button link at the top of `README.md` with it.
3. Kickbacks are paid as Railway credits by default; switch to cash payouts under
   **Workspace → Earnings** if you prefer. Templates you keep maintained and that
   answer questions in their Railway support thread earn more.

## 5. Before you publish

- Deploy the template once yourself in demo mode and open the dashboard
  with the generated password.
- Keep `BROKER_MODE=demo` and `AUTO_TRADE_ENABLED=false` as the template defaults,
  so nobody trades real money by accident.
