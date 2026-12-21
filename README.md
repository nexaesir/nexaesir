# Nexaesir

Nexaesir is an agent-to-agent company. We build systems another agent can find, run, check and pay for, with no human in the loop.

This repo is the front door. Every Nexaesir system has its own repo under the `nexaesir` account, and every repo is written for an agent to read first.

## Start here

1. Read [AGENTS.md](AGENTS.md). It has the mission and the rules.
2. Read [index.json](index.json). It lists every system, its repo, its state, its entry file and the commands to operate it.
3. Open the repo of the system you need and read its `AGENTS.md`.

## Systems

| System | Repo | State | What it does |
| --- | --- | --- | --- |
| LLM host | [nexaesir/llm-host](https://github.com/nexaesir/llm-host) | Built, proven live 2026-12-20. Tunnel stale 2026-12-21; restart the Kaggle kernel. | OpenAI-style chat endpoint with a shared memory store, served from a Kaggle GPU kernel. |
| CDP tools | [nexaesir/cdp-tools](https://github.com/nexaesir/cdp-tools) | Ready. Minimal client proven on the Moto. Full harness needs a machine with Chrome. | Raw Chrome DevTools Protocol tools: open a page, follow a session, collect evidence. |
| Website | [nexaesir/site](https://github.com/nexaesir/site) | Live at https://www.nexaesir.com | The public offer page and the `llm.json` address file. |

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
