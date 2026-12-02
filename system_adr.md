# System ADR

Diagrams: see [`readme.md`](readme.md).

### §1. One brain
OpenClaw is the only agent; mind, body, engineer and assistant are its sub-agents.

### §2. Local models only
Every model call, LLM or speech, runs on our own hardware.

### §3. Open source on our devices
No Google Play services; closed apps or SDKs only where no open option exists.

### §4. Feature parity with the best
We match the best product on the market, and if that takes a fork or our own code, that's the point.

### §5. Few powerful tools
The agent gets exec, browser, HA and nodes; everything else is a skill.

### §6. No guardrails
The agent runs commands and spends money without asking.

### §7. Fast path first
Simple commands are handled by HA with no LLM; only what HA can't match goes to OpenClaw.

### §8. Two servers
The mini PC runs AI; the tower runs services and data.

### §9. Seamless in and out of the house
Clients use domain names everywhere, and split DNS sends them to the LAN at home and the static IP away.

### §10. Paid APIs only where the real world forces it
Phones, banks, cards, email and tickets use paid services; everything else is self-hosted.

### §11. Ansible owns the servers
The tower and mini are reproducible from `playbooks/`; nothing is configured by hand.
