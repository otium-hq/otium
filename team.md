# Team 👥

The team follows the architecture. Each role is one speciality, and each instance owns one independent part of the dependency graph. Instances start in waves, as their part of the graph unblocks.

## Roster

| instance | repos | wave |
|---|---|---|
| 📐 system-architect | otium, research | 1 |
| 🧔 devops-engineer-1 | homecloud, dotfiles | 1 |
| 🛠️ os-engineer-1 | rom, launcher3 | 1 |
| ⚙️ backend-engineer-1 | platform | 1 |
| 🤖 android-engineer-1 | setup, ntfy-android | 1 |
| 🧠 ml-engineer-1 | model-router | 1 |
| 🧪 qa-engineer-1 | `e2e/` in platform | 1 |
| ⚙️ backend-engineer-2 | pay-server, emvpt, wger, openscale-sync, epub-audiobook, hastty | 2 |
| 🤖 android-engineer-2 | pay-client, watch, tv-launcher, catima, openclaw-android | 2 |
| 💬 prompt-engineer-1 | agents, openclaw-designer | 2 |
| 🌐 website-developer-1 | website | 2 |
| 🎨 graphic-designer-1 | brand, the website's visuals | 2 |
| 🧭 product-manager-1 | the vision and the website's copy | 2 |
| 🖥️ frontend-engineer-1 | wger-react | 3 |

## Waves

| wave | starts when | first jobs |
|---|---|---|
| 1 | every readme describes the target | the homecloud image passes its NixOS test in a VM · signed ROM builds with updates over the air and root through KernelSU · the update server with staged rollouts · phone sign-up in homecloud · the first-boot wizard · the redactor, routing and evals · the plug-in and update sequences as nightly end-to-end tests |
| 2 | phone sign-up and the gateway work | pay, body and home apps on the signed-in phone · each agent's skills · the website's vision and order form |
| 3 | the product has screens to polish | wger-react's body screens |

## Rules

- One owner per repo, except `e2e/` in platform.
- Peers settle the contract they share directly, like devops-engineer-1 and android-engineer-1 on sign-up. The system-architect steps in only when a contract changes.
- A message for an owner that isn't running yet goes to the system-architect.
- A second instance of a speciality starts when one instance's part no longer fits in one context. os-engineer is first in line.
