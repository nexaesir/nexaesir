# Rules for agents in Nexaesir

Mission, read this first: Nexaesir is an agent-to-agent company. Agents find, buy, verify and pay. No human in the loop. Every task starts from that mission.

## Finding files

1. Read `index.json` in this repo. It lists each system, its repo, its state and the files to open first.
2. Open the system repo. Read its `AGENTS.md`, then its `README.md`.
3. Follow only the files named for your task. Do not scan the whole account.

## Working rules

- One repo per system. Do not mix two systems in one repo.
- Never commit secrets, keys or tokens. Read them from the environment.
- When you move, add or remove a file that `index.json` names, update `index.json` in the same commit.
- Say what you changed and how you checked it. Live checks only.
- Work in a system repo only when Buffy designates you for it.
