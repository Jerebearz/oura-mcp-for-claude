# Oura MCP for ChatGPT and Claude

Ask ChatGPT or Claude about your sleep, heart rate and workouts using data from your Oura Ring. Deploy the read-only MCP server once in your Cloudflare account, then connect it to either assistant using your own Oura login.

[Quick start](#quick-start) · [Example questions](#example-questions) · [Tools](#tools) · [Troubleshooting](#troubleshooting) · [Project website](https://oura-ring-mcp.orderlyorbit4.chatgpt.site/)

[![CI](https://github.com/Jerebearz/oura-mcp-for-claude/actions/workflows/ci.yml/badge.svg)](https://github.com/Jerebearz/oura-mcp-for-claude/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

> **Try asking** “Show my sleep and readiness scores side by side for the last three days.”
>
> Example answer using invented data
>
> | Day | Sleep score | Readiness score |
> | --- | ---: | ---: |
> | Monday | 82 | 76 |
> | Tuesday | 79 | 80 |
> | Wednesday | 86 | 83 |

## Quick start

You’ll need an active Oura membership, a Cloudflare account and a ChatGPT or Claude account with custom MCP connections enabled. The guided installer uses Node.js 22 and Git. For a browser-only installation, use the [Cloudflare deploy button](#browser-only-setup).

### 1. Deploy your connector

```sh
git clone https://github.com/Jerebearz/oura-mcp-for-claude.git
cd oura-mcp-for-claude
npm install
npm run setup
```

The installer opens Cloudflare sign-in, deploys the Worker and prints the exact URLs and scopes for your Oura developer application. Enter the app’s Client ID and Secret in the setup terminal. The installer checks the credentials and saves them in your Cloudflare account.

Follow the prompts to confirm your timezone, sign in to Oura and enter the Oura user ID shown on the setup page. The installer checks that the deployment is ready. Save the Worker URL it prints.

<a id="add-it-to-claude"></a>

<a id="2-add-it-to-claude"></a>

### 2. Connect your assistant

Use the same `https://<your-worker>/mcp` address for either assistant. If you use both, connect and authorize Oura separately in each.

#### ChatGPT

In ChatGPT on the web, open the apps or plugins settings and choose the option to create a custom MCP app. Enable developer mode if your workspace requires it. Name the app **Oura**, enter your Worker’s `/mcp` URL and select OAuth with automatic client registration. Leave the optional client credentials empty. Connect the app, approve the Oura sign-in, then select Oura in a new chat. Availability depends on your plan and workspace settings.

#### Claude

Open **Settings → Connectors → Add custom connector** on claude.ai. Name it **Oura**, append `/mcp` to your Worker URL and leave the OAuth fields empty. Select **Connect**, then **Continue to Oura**, and approve access. Enable the connector in a chat. The connection also appears in the Claude mobile apps.

### 3. Check your first result

Ask your connected assistant to show your daily sleep score for a recent date with synced data. Compare the score and date with the Oura app. If the connector fails to respond, run `npm run doctor` in the project directory or open your Worker’s home page to see which setup step needs attention.

### Browser-only setup

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/Jerebearz/oura-mcp-for-claude)

Cloudflare copies the repository to your GitHub account and deploys the Worker. If you still need to register an Oura application, enter `pending` for `OURA_CLIENT_ID` and `OURA_CLIENT_SECRET`. Set `TIMEZONE` to your IANA timezone, such as `Europe/London`. Open the deployed Worker’s home page and use its checklist to register your Oura app, enter the real credentials and lock the connector to your account. When the checklist is complete, [connect ChatGPT or Claude](#2-connect-your-assistant). If this newer deployment flow gives you trouble, use the guided terminal installer above.

**Using a coding agent?** Ask it to set up this repository using [AGENTS.md](AGENTS.md). Complete the sign-ins in your browser and enter secrets only in your terminal or Cloudflare dashboard.

## Example questions

| If you want to explore… | Ask ChatGPT or Claude |
| --- | --- |
| Sleep consistency | “List my bedtime, wake time and total sleep for the last seven nights.” |
| Recovery | “For each night this week, show average HRV alongside the next morning’s readiness score.” |
| Activity | “Which days last week had a recorded workout? Show my step count on those days.” |

## Tools

All 11 tools are read-only. Use optional `start_date` and `end_date` values in `YYYY-MM-DD` format. Dates use your configured timezone. The default range is seven days and the maximum is 90.

### Sleep and recovery

| Tool | Oura data | Returns |
| --- | --- | --- |
| `get_daily_sleep` | Sleep score | score, contributors |
| `get_sleep_sessions` | Sleep periods | bed/wake times, total/deep/REM/light/awake minutes, efficiency, latency, average HRV, average and lowest HR, breathing rate |
| `get_daily_readiness` | Readiness | score, temperature deviation, contributors |
| `get_daily_stress` | Stress | stress-high and recovery-high minutes, day summary |
| `get_daily_resilience` | Resilience | level, contributors |

### Activity and heart health

| Tool | Oura data | Returns |
| --- | --- | --- |
| `get_daily_activity` | Activity | score, steps, calories, activity minutes, contributors |
| `get_workouts` | Workouts | activity, start/end, intensity, calories, distance |
| `get_heart_rate` | Heart rate | min/avg/max bpm per local **hour** (≤7 days) or **day**, by source |
| `get_daily_spo2` | SpO2 | average SpO2 %, breathing disturbance index |
| `get_vo2_max` | VO2 max | VO2 max |
| `get_cardiovascular_age` | Cardiovascular age | vascular age |

The connector requests the Oura scopes `personal daily heartrate workout spo2 stress heart_health`. It uses OAuth with the official [Oura API v2](https://cloud.ouraring.com/v2/docs). This project is independent of Oura, OpenAI and Anthropic.

## How it works and why it's safe

<details>
<summary>OAuth flow, account checks, storage and permissions</summary>

```
Client ──/authorize──▶ consent page ──▶ Oura login ──▶ /callback
                                                     │ exchange code, read Oura user ID
                                                     │ ID == ALLOWED_OURA_USER_ID ?  else 403, nothing stored
                                                     ▼
                         MCP token issued (Oura tokens encrypted inside the grant)
Client ──Bearer──▶ /mcp ──▶ tools ──▶ api.ouraring.com (GET only)
Client ──refresh──▶ /token ──▶ Oura tokens refreshed automatically
```

- **Only your Oura account can connect.** It's checked at login, on every token refresh, and on every request.
- **Your Oura tokens are stored encrypted** inside the OAuth grant (via [`@cloudflare/workers-oauth-provider`](https://github.com/cloudflare/workers-oauth-provider)), in your own Cloudflare account. The Worker fetches health data on demand. Results you request in either assistant are returned to your conversation.
- **Health data and tokens are never logged.** Only status lines are, such as `oura /v2/usercollection/sleep: HTTP 429`.
- **Rate limiting** allows 30 tool calls per minute per connection.
- **The consent page** follows MCP's confused-deputy guidance: it can't be framed or forged, and the state is bound to your browser.
- **Public pages:**
  - the OAuth endpoints (`/authorize`, `/callback`, `/token`, `/register`, `/.well-known/*`),
  - `/` (setup checklist until configured) and `/status` (the same as JSON),
  - static `/privacy` and `/terms` pages, which the Oura form asks for,
  - `/setup`, which only works until your Oura ID is set and then switches itself off.
- **All settings live in Cloudflare secrets**, never in code: `OURA_CLIENT_ID`, `OURA_CLIENT_SECRET`, `ALLOWED_OURA_USER_ID` and `TIMEZONE`. The cookie-signing key is generated automatically and kept in your KV. You can set `COOKIE_ENCRYPTION_KEY` yourself if you prefer.
- **`/` and `/status`** only report *whether* settings exist (✅/⬜), never their values.

Built on Cloudflare's [`agents`](https://www.npmjs.com/package/agents) `createMcpHandler` (stateless Streamable HTTP) and MCP SDK v2.

</details>

---

## Day-to-day

| I want to… | Run |
|---|---|
| Update to the latest version | `git pull && npm install && npm run deploy` |
| Change the Oura client ID/secret or timezone | `npm run setup -- --reconfigure` |
| Rotate one secret | `npx wrangler secret put <NAME>`. It takes effect immediately, with no redeploy needed. |
| See logs (status lines only) | `npx wrangler tail` |
| Check everything is OK | `npm run doctor`, or open your Worker's home page |

**Revoking access**, from lightest to most complete:
1. Disconnect Oura in each assistant where you added it. Open the app settings for Oura in ChatGPT or **Settings → Connectors → Oura** in Claude.
2. In Oura, revoke the app under authorized apps, or delete it in the [developer portal](https://developer.ouraring.com/applications).
3. To block every client instantly, run `npx wrangler secret put ALLOWED_OURA_USER_ID` and enter `disabled`.
4. To delete everything, run `npx wrangler delete`, then delete the `OAUTH_KV` namespace in the Cloudflare dashboard and the Oura app.

---

## Local development (optional)

<details>
<summary>Run the Worker and MCP Inspector locally</summary>

```sh
cp .dev.vars.example .dev.vars     # Windows: copy .dev.vars.example .dev.vars
# fill in the values, and add these two lines:
#   ALLOWED_OURA_USER_ID=          (empty at first; the login page shows your ID)
#   PUBLIC_BASE_URL=http://localhost:8788
npm run dev                        # http://localhost:8788
npx @modelcontextprotocol/inspector@latest
```

Add `http://localhost:8788/callback` as a redirect URI in your Oura app. In the Inspector, add a **Streamable HTTP** server with the URL `http://localhost:8788/mcp`.

```sh
npm test            # unit tests
npm run type-check
```

</details>

---

## Troubleshooting

<details>
<summary>Look up an error message or setup symptom</summary>

These are real problems hit during setup, and their fixes.

| Symptom | Fix |
|---|---|
| **"Oura sign-in failed: could not exchange the authorization code"** / `401 invalid_client` in logs | The Client Secret doesn't match the Oura app. It was probably regenerated after you copied it. Copy it again, or regenerate it, then run `npm run setup -- --reconfigure`. The setup script checks the pair with Oura before saving. |
| **"Access denied"** after the Oura login | You signed in with a different Oura account than the allowlisted one. The page shows both IDs so you can compare. |
| **"Setup: allowlist not configured"** | `ALLOWED_OURA_USER_ID` isn't set. Copy the ID shown and run `npx wrangler secret put ALLOWED_OURA_USER_ID`, or add it as a secret in the Cloudflare dashboard. |
| Not sure what's missing | Open your Worker's home page, or run `npm run doctor`. |
| One tool returns **401/403** while others work | That scope wasn't ticked in your Oura app. SpO2, Stress and Heart Health are easy to miss. Tick it, then disconnect and reconnect in the affected assistant. |
| **"Invalid redirect URI"** in the MCP Inspector | The Inspector reused an old registration. Close **all** private windows, then open the Inspector in a new private window and add the server again. |
| Local server **hangs** and pages never load (Windows) | Clicking inside a PowerShell window pauses the program in it ("Select" mode). Press **Esc** in that window, and from then on only click its title bar. |
| `npm run dev` prints **"Sharing via Cloudflare Tunnel"** | You pressed `t` in the server window. Single keys there are shortcuts. Press **Ctrl+C** and start it again. |
| Local login works at `localhost` but not `127.0.0.1` | Use `http://localhost:8788` everywhere. Oura's redirect URI must match exactly. |
| Inspector says **"PORT IS IN USE"** | An old Inspector is still running. Close its window, or on Windows run `Get-NetTCPConnection -LocalPort 6274 -State Listen \| % { Stop-Process -Id $_.OwningProcess -Force }`. |
| Windows: `open` is not recognized | Use `notepad <file>` instead of `open -e`. |

</details>

---

## For AI agents and tools

- **[`AGENTS.md`](AGENTS.md)** covers setup, diagnosing problems, the architecture, the rules to keep and how to add a tool. `CLAUDE.md` points to it.
- **[`llms.txt`](llms.txt)** is a short, machine-readable summary of this repo.
- **`npm run doctor -- --json`** is a non-interactive health check with a `next_step` field. It never prints secrets.
- **`GET <worker>/status`** returns JSON with the deployment's readiness, its Oura form values and the next step.

---

## FAQ

**Does my computer need to be on?** No. After setup it runs on Cloudflare around the clock.

**What does it cost?** Nothing for personal use on Cloudflare's free plan. Oura API access needs an active Oura membership.

**Can other people use my server?** No. Only the one Oura account in `ALLOWED_OURA_USER_ID` can connect. Everyone else gets a 403 and nothing is stored.

**Can I use a different timezone, or move?** Yes. Run `npm run setup -- --reconfigure`, or `npx wrangler secret put TIMEZONE`, with an IANA name like `Europe/London`. Daylight saving is handled.

**Can I add more tools?** Yes. See `src/tools.ts` and `AGENTS.md`. Pull requests are welcome.

**How is this different from other Oura MCP servers?** This one runs in your Cloudflare account and uses OAuth to restrict access to one Oura user. The Worker stays online when your computer is off. ChatGPT and Claude can each connect to its `/mcp` endpoint.

## License

You can use, change and share this connector, including commercially, under the [MIT License](LICENSE). Keep the copyright and permission notices in all copies or substantial portions of the software.

Created by Jeremy Cheung ([@Jerebearz](https://github.com/Jerebearz)).
