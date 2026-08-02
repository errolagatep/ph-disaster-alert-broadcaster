# PH Disaster Alert Broadcaster

An n8n workflow that watches three public hazard feeds for events affecting the Philippines and pushes a single, human-readable alert to Telegram — earthquakes, typhoons, floods, volcanic activity, droughts, and severe rainfall/wind. It polls every 30 minutes, filters to what actually matters by severity, suppresses anything it has already reported in the last 48 hours, and has an OpenAI model write the alert text. Every data source is free; OpenAI is the only paid component, and the workflow still sends a correctly formatted alert if that call fails.

**Stack:** n8n · USGS Earthquake API · GDACS RSS · Open-Meteo Forecast API · OpenAI · Telegram Bot API

---

## Architecture

```
Schedule Trigger (every 30 min)
 ├─ HTTP: USGS Earthquakes ──────────────────► Code: Normalize Earthquakes ──┐
 ├─ HTTP: GDACS RSS ─► XML: Parse GDACS Feed ─► Code: Normalize GDACS ───────┼─► Merge (append, 3 inputs)
 └─ City Config ─► HTTP: Open-Meteo Forecast ─► Code: Normalize Weather ─────┘        │
                                                                                      ▼
                                                             Code: Dedupe & Gate (48h static-data window)
                                                                                      │  0 items ⇒ run ends here, no message
                                                                                      ▼
                                                             Code: Build OpenAI Prompt
                                                                                      ▼
                                                             HTTP: OpenAI Chat Completion  (onError: continue)
                                                                                      ▼
                                                             Code: Compose Final Message  (AI text, or template fallback)
                                                                                      ▼
                                                             Telegram: Send Alert
```

19 nodes. Three independent source branches fan out from one trigger, each normalizing a different API's shape into a common event schema, then fan back into a single Merge before dedupe.

## How it works

**Three feeds, one schema.** USGS returns GeoJSON, GDACS returns RSS/XML, Open-Meteo returns per-city hourly forecast arrays. Each branch has its own Code node that flattens its source into the same `{id, type, severity, location, headline, timestamp}` event shape, so everything downstream is source-agnostic. Adding a fourth feed means adding one branch and one normalizer — nothing after the Merge changes.

**Severity thresholds live in one place per source.** Magnitude cutoffs, rainfall thresholds (`RAIN_WARNING` / `RAIN_CRITICAL`), and wind thresholds (`WIND_WARNING` / `WIND_CRITICAL`) are named constants at the top of their Code nodes, and the monitored cities are a single `CITIES` array of `{name, lat, lon}`. Tuning the workflow is editing a constant, not rewiring nodes.

**48-hour deduplication.** `Code: Dedupe & Gate` keeps a rolling window of already-broadcast event IDs in n8n's workflow static data. A typhoon that stays in the GDACS feed for four days gets reported once, not 192 times. If the gate has nothing new, it emits zero items and the run ends silently — no empty "all clear" spam.

**Degrades instead of failing.** Every outbound HTTP node — all three sources plus OpenAI — is set to `onError: continueRegularOutput`. One dead feed doesn't take down the other two, and if the OpenAI call fails, `Code: Compose Final Message` falls back to a plain template built from the same event data. This was verified live: pointing the workflow at a nonexistent model name 404'd the OpenAI node, and the workflow still composed and delivered a template-formatted Telegram alert rather than dropping it.

## Setup

1. **Import** `workflow.json` into n8n (Workflows → Import from File).
2. **Telegram**: create a bot via [@BotFather](https://t.me/BotFather), add it as an administrator of your alert channel, and get the channel's chat ID (channel IDs are negative, e.g. `-1001234567890`). Add a **Telegram API** credential in n8n and attach it to `Telegram: Send Alert`.
3. **OpenAI**: add an **OpenAI** credential and attach it to `HTTP: OpenAI Chat Completion` (authentication is already set to Predefined Credential Type → OpenAI).
4. **Replace the placeholder**:

   | Placeholder | Where | Set to |
   |---|---|---|
   | `YOUR_CHAT_ID` | `Telegram: Send Alert` → `chatId` | Your Telegram channel/group chat ID |

5. **Activate** the workflow so the Schedule Trigger runs every 30 minutes.

No API keys are stored in `workflow.json` — credentials are referenced by name and attached inside n8n.

### Where to tune things

| What | Where |
|---|---|
| Poll frequency | `Every 30 Minutes` → Rule → Interval |
| Earthquake magnitude cutoff | `Code: Normalize Earthquakes` (`MIN_MAGNITUDE`) + `minmagnitude` on `HTTP: USGS Earthquakes` |
| Rainfall / wind thresholds | `Code: Normalize Weather` (`RAIN_CRITICAL`, `RAIN_WARNING`, `WIND_CRITICAL`, `WIND_WARNING`) |
| Cities monitored | `City Config` (`CITIES` array) |
| OpenAI model | `Build OpenAI Prompt` (`OPENAI_MODEL` constant) |
| Dedupe window (default 48h) | `Code: Dedupe & Gate` (`STALE_MS`) |

## Testing it

With no active hazards, a manual run correctly ends quietly at the dedupe gate with no Telegram message — that's the expected result, not a failure. To force a test alert, temporarily lower a threshold (e.g. `RAIN_WARNING` from `15` to `0.1` in `Code: Normalize Weather`); almost any real rainfall reading will then trigger a WARNING. **Put the threshold back afterwards**, or you'll get false alerts every 30 minutes.

## Notes and limitations

- **Dedupe only works in production runs.** n8n's workflow static data persists across active/scheduled executions but *not* across manual "Test workflow" runs in the editor. Re-running the same test manually will look like the dedupe isn't working — it is; you just can't observe it until the workflow is activated and the Schedule Trigger has fired more than once with the same event still present. This is expected n8n behavior.
- Weather coverage is limited to the cities listed in `City Config`, not the whole country. USGS and GDACS coverage is geographic and needs no city list.
- Alert text is AI-generated and intended for awareness, not as an authoritative source. PAGASA and PHIVOLCS remain the official channels.
