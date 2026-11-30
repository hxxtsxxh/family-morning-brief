<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/hero-dark.svg">
  <img alt="Morning Chai: turns 32 news feeds into one short, sourced WhatsApp briefing each morning, and sends nothing if a check fails" src=".github/readme/hero-light.svg" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/chips-dark.svg">
  <img alt="58 scheduled briefs delivered; 327 successful workflow runs; 54 node:test tests passing; 32 news feeds" src=".github/readme/chips-light.svg" width="100%">
</picture>

## Why it exists

A family group chat wanted one calm news digest in the morning instead of a dozen forwarded links. Morning Chai posts 6–8 stories, one headline and one sentence each, around 7:30 AM Pacific. It runs entirely on free tiers (GitHub Actions, public feeds, free LLM APIs) with no server, and it is built so the model can't invent a source: every link and publisher name comes from the feeds, never from the LLM.

Numbers above are from this repo's own Actions history: 58 scheduled runs that actually delivered a brief (Oct 2 to Nov 29, 2026), out of 327 successful runs including gated no-op retries and manual dry runs.

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/architecture-dark.svg">
  <img alt="Morning Chai architecture: GitHub cron and cron-job.org trigger a schedule gate; the pipeline ingests and clusters feeds, an LLM editor picks stories, guardrails validate and fact-check, OpenClaw delivers to WhatsApp, and encrypted state is saved to a branch" src=".github/readme/architecture-light.svg" width="100%">
</picture>

- **Ingest and normalize.** [`feeds.mjs`](src/feeds.mjs) pulls 32 RSS/Atom feeds and Google News searches restricted to trusted outlets; one failing feed never fails the run. [`normalize.mjs`](src/normalize.mjs) canonicalizes URLs and drops stale, undated, opinion and untrusted-publisher items.
- **Union-find dedupe.** [`dedupe.mjs`](src/dedupe.mjs) treats two headlines as the same event if their content-token Jaccard similarity is at least 0.5, or if they share most content words and at least two named entities, then merges matches with union-find. It is deliberately conservative: a missed merge is cheap because the editor can group candidates and validation rejects near-duplicate headlines.
- **Rank with quotas and memory.** [`rank.mjs`](src/rank.mjs) scores clusters by coverage, source weight, freshness and configured boost keywords, applies per-section quotas, skips links already sent, and passes up to 90 candidates to the editor.
- **ID-only citations.** The editor model (an OpenAI-compatible client in [`llm.mjs`](src/llm.mjs): Gemini first, Groq fallback, retries and one 5-minute wait if every model is busy) returns stories that reference candidate IDs. [`compose.mjs`](src/compose.mjs) resolves those IDs back to real items, so URLs and source names are attached from the feeds.
- **Fail closed.** [`validate.mjs`](src/validate.mjs) checks story count, section limits, length, a source and https link on every story, duplicates and hype words; a second model call in [`factcheck.mjs`](src/factcheck.mjs) checks each gist against its source excerpts. One correction retry, then nothing is sent and the failure is logged.
- **Stateless runner, encrypted state.** The [workflow](.github/workflows/morning-brief.yml) has four UTC cron slots so it lands near 7:15 PT in both DST offsets, plus an external cron-job.org trigger; a gate allows exactly one send per day. OpenClaw's WhatsApp gateway is started only for delivery. The linked-device session and send history are AES-256 encrypted with a secret passphrase and kept as a single force-pushed commit on the `state` branch.

A preview run (no LLM, no secrets) from 2026-11-30:

```text
$ npm run brief:preview
INFO  retrieval: 31/32 feeds ok, 1479 raw items
INFO  normalize: 531 fresh stories
INFO  dedupe: 531 stories → 485 event clusters
INFO  rank: 90 candidates for the editor (0 clusters skipped as already sent)
INFO  brief ready: 8 stories, ~217 words, 3090 chars, editor=heuristic-preview
INFO  dry run: nothing sent. Saved to out/brief-2026-11-30.txt
```

## Run it locally

Requires Node.js 24+.

```bash
git clone https://github.com/hxxtsxxh/family-morning-brief.git
cd family-morning-brief
npm ci
npm test                  # 54 tests, also validates the config
npm run brief:preview     # feeds → dedupe → rank → format, no model, nothing sent
npm run brief:dry-run     # full pipeline with the LLM; prints and saves, never sends
```

`brief:dry-run` needs `GEMINI_API_KEY` (and optionally `GROQ_API_KEY`) in `.env`; see [`.env.example`](.env.example). Feeds, sections, interests and length limits live in [`config/brief.config.yaml`](config/brief.config.yaml); the editorial rules are in [`prompts/editor.md`](prompts/editor.md).

## Operating it

In production everything runs from GitHub Actions:

- **Secrets:** `GEMINI_API_KEY`, `GROQ_API_KEY` (optional), `STATE_PASSPHRASE`. **Variables:** `FAMILY_WHATSAPP_GROUP_ID` (a group JID; anything else is refused), `MORNING_BRIEF_ENABLED`, `MORNING_BRIEF_DRY_RUN` (a kill switch that blocks all sends).
- **Link WhatsApp:** run the [WhatsApp setup](.github/workflows/whatsapp-setup.yml) workflow with action `login` and scan the QR code printed in the job log from WhatsApp's Linked devices screen; `list-groups` prints group JIDs.
- **Manual runs:** `gh workflow run morning-brief.yml -f mode=dry-run` (or `preflight`, `send`, `scheduled`). A second send on the same day is refused unless forced.
- **Changing the send time:** edit `send_time` in the config, then run `npm run schedule:cron` to print the matching cron lines.

**Limitations.** Google News items carry only a headline, so their gists stay close to it; cross-checking counts independent outlets rather than reading full articles; OpenClaw links as a WhatsApp Web device, which is not an official WhatsApp API. The bot only broadcasts and never reads group messages.

## Stack

| Layer | Tools |
| --- | --- |
| Pipeline | Node.js 24 (ESM), fast-xml-parser, yaml, `node:test` |
| Models | Gemini and Groq through OpenAI-compatible endpoints |
| Delivery | OpenClaw gateway, WhatsApp channel |
| Ops | GitHub Actions cron, cron-job.org, AES-256 encrypted state branch |
