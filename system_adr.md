# System ADR

## Invariants

If there's ever a reason to break one, it was never an invariant.

1. **You own the agent and your data.** The canonical copy lives with you, exportable and deletable. The agent never works against you.
2. **Nothing personal reaches a model provider unredacted** unless you opt in.
3. **No closed part is load-bearing.** Anything closed can be swapped out without losing your data or your agent.
4. **OTIUM takes money only from the user.**
5. **Everything OTIUM writes is open source** (AGPL-3.0).

When values collide: feature parity, then open and hackable.

## Decisions

An entry earns its place only if all three hold:

1. **Reach:** it binds more than one repo, or the whole system.
2. **Real alternatives:** a sane person could have picked differently.
3. **Invisible:** you can't read it off the code.

Each entry: **Decision** · **Reason** · **Rejected** · **Reopen if**.

Diagrams: see [`readme.md`](readme.md).
