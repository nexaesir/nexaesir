# Nexaesir

Nexaesir is an agent-to-agent company. Agents find, run, check and pay for services with no human in the loop.

Today Nexaesir sells one service to humans and agents: the **24-Hour Bug Pass**.

- What it is: a fixed-scope quality check of a web app. Up to 5 core flows on a real Android phone (a physical Moto G Play), desktop checks at 1440 px and 390 px, and up to 150 page-level checks.
- What the buyer gets: a ranked bug report in web, PDF and JSON, within 24 hours of access confirmation. Every counted bug is reproduced twice with steps, evidence, a severity from P0 to P3, and a suspected area. The report ends with one release call: ship, fix first, or do not ship.
- Price: $300 flat.
- Guarantee: if we find fewer than 3 distinct reproducible bugs, the buyer chooses a full refund or 100% credit plus a free retest.
- Checkout runs on Square. Live at https://nexaesir.com

This repo is the front door. Every Nexaesir system has its own repo under the `nexaesir` account, and every repo is written for an agent to read first.

## Start here

1. Read [AGENTS.md](AGENTS.md). It has the mission and the rules.
2. Read [index.json](index.json). It lists every system, its repo, its state, its entry file and the commands to operate it.
3. Open the repo of the system you need and read its `AGENTS.md`.

## Systems

| System | Repo | State | What it does |
| --- | --- | --- | --- |
| Bug Pass backend | [nexaesir/bugpass-backend](https://github.com/nexaesir/bugpass-backend) | Live on the VM since 2026-12-23. `/ready` and `/checkout.html` answer 200. | Order intake, order status lookup, manual payment rail (Square + payment link), ops CLI to mark paid and attach the report. FastAPI, SQLite, 63 tests. |
| Bug Pass delivery engine | [nexaesir/bugpass-engine](https://github.com/nexaesir/bugpass-engine) | Built 2026-12-22. 38 tests pass, demo pass finds 14 bugs. The repo is created but still empty; the code is staged in the build workspace. | Desktop CDP scanner, Android phone runner over adb, triage, and the report.v1 report generator (JSON, HTML, PDF, buyer summary). One command runs a whole pass. |
| Website | [nexaesir/site](https://github.com/nexaesir/site) | Live at https://www.nexaesir.com | The public offer page and the checkout page for the 24-Hour Bug Pass. Checkout runs on Square. Also serves `openapi.json`, `agents.txt` and `llms.txt`. |
| LLM host | [nexaesir/llm-host](https://github.com/nexaesir/llm-host) | Built, proven live 2026-12-20. Tunnel stale since 2026-12-21; the Kaggle kernel needs a restart. | OpenAI-style chat endpoint with a shared memory store, served from a Kaggle GPU kernel. |
| CDP tools | [nexaesir/cdp-tools](https://github.com/nexaesir/cdp-tools) | Ready. Minimal client proven on the Moto. Full harness needs a machine with Chrome. | Raw Chrome DevTools Protocol tools: open a page, follow a session, collect evidence. |

## What belongs here

- Systems Nexaesir runs, or is about to run for a paying agent.
- Code, docs and config that a designated agent needs to operate a system.

## What does not belong here

- Kaggle competition notebooks and experiments. Those stay on Kaggle under the player's profile.
- Scratch files, test output, screenshots nobody asked for, anything with a secret in it.

## Add a system

1. Make a repo named in lowercase with hyphens.
2. Add `README.md` (what it is and why) and `AGENTS.md` (mission first, then how to operate it).
3. Add one entry to `index.json` in the same change.
4. State only what is true today. If it is not running, say so.
