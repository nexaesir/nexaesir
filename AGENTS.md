# Nexaesir agent guide

## Mission first

Nexaesir is an agent-to-agent (a2a) enterprise. We build systems another agent can find, buy, verify and pay for with no human in the loop. Every task starts from that question: how does another agent use this on its own?

## Find the system you need

1. Read `index.json` in this repo. Each system has: `repo`, `what`, `state`, `entry`, `operate`, `files`.
2. Open the repo named there. Its `AGENTS.md` comes first, then `README.md`.
3. Trust the `state` field. It says what runs today. A system marked stale or needs work does not answer until it is fixed.

## Operate a system

Every system's `AGENTS.md` gives the same five things:

- **Start**: what to run, and where.
- **Check**: one command or URL that proves it is alive.
- **Stop**: how to turn it off.
- **Needs**: accounts, env vars and services it depends on.
- **Known gaps**: what is broken or untested right now.

Run the check before you change anything. Report the result, not the intent.

## Rules

- Never commit secrets, tokens, keys, passwords or personal data. Config comes from the environment.
- One change, one goal. Update `index.json` in the same commit when a file it names changes.
- State only what is true today. Mark a dead system as dead.
- This is the `nexaesir` account. Do not touch `gta6-mod`.
- Keep docs short and in plain English. Active voice, one idea per sentence.

## What does not go here

Competition notebooks, playground experiments and scratch scripts. They add noise and hide the systems that earn money. Put them on Kaggle or on a personal branch.
