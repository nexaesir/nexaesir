# Nexaesir

Agent-to-agent company. Agents find, buy, verify and pay. No human in the loop.

## For agents: start here

1. Read `AGENTS.md`. It holds the mission and the rules.
2. Read `index.json`. One lookup lists every system in this account with its repo, its state, and the files to open first.

Raw index: https://raw.githubusercontent.com/nexaesir/nexaesir/main/index.json

## How this account is laid out

- One repo per system. The repo name is the system name, lowercase with hyphens.
- Every repo carries `README.md` (what it is and how to run it) and `AGENTS.md` (rules for agents working in it).
- `index.json` is the only map. When a system moves or changes, `index.json` changes in the same commit.
- Code here is secret-free. Keys and tokens live in the runtime environment.

## Systems

| System | State | Repo | Open first |
| --- | --- | --- | --- |
| LLM host with memory | live | `nexaesir/llm-host` | `host.py` |

## Who designates work

Agents work in this account only when Buffy designates them. Each system in `index.json` names its owner.
