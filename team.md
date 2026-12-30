# Team 👥

The team follows the architecture. Each role is one speciality, and each instance owns one independent part of the dependency graph.

## Roster

| instance | repos |
|---|---|
| 📐 system-architect | otium, research |
| 🧔 devops-engineer-1 | dotfiles, `host/` in platform |
| 🧔 devops-engineer-2 | homecloud |
| 🛜 network-engineer-1 | `router/` in homecloud |
| 🛠️ os-engineer-1 | rom, launcher3 |
| ⚙️ backend-engineer-1 | platform |
| 🤖 android-engineer-1 | setup, ntfy-android |
| 🧠 ml-engineer-1 | model-router |
| 🧪 qa-engineer-1 | `e2e/` in platform |
| ⚙️ backend-engineer-2 | pay-server, wger, openscale-sync, epub-audiobook, hastty |
| 🤖 android-engineer-2 | pay-client, watch, tv-launcher, catima, openclaw-android |
| 💬 prompt-engineer-1 | agents, openclaw-designer |
| 🛒 ecommerce-engineer-1 | website |
| 🖥️ frontend-engineer-1 | wger-react |
| 🧭 product-manager-1 | the vision and the website's copy |
| 🎨 graphic-designer-1 | brand, the website's visuals |
| 🪑 industrial-designer-1 | parts: shape, look, order files |
| 🔩 mechanical-engineer-1 | parts: heat, airflow, strength, fit |

## Order

At most five agents run at once: the system-architect and four others. When one finishes its part, the next one whose dependency is met takes the slot.

| # | instance | waits for | first job |
|---|---|---|---|
| 1 | 🧔 devops-engineer-1 | — | the build host runs NixOS, and every pipeline is green on it |
| 1 | 🧔 devops-engineer-2 | — | the homecloud image passes its NixOS test in a VM · phone sign-up |
| 1 | 🧠 ml-engineer-1 | — | the redactor: planted personal data never reaches a provider, on a home server with no GPU · then routing and evals |
| 2 | 🛜 network-engineer-1 | — | the ASUS BT8 image, tested on a virtual router with settings from the home server · then what OpenWrt still needs for the Flint 3 |
| 2 | 🛠️ os-engineer-1 | — | signed Pixel 8 builds with updates over the air and KernelSU · then the overnight run for every other device |
| 3 | 🤖 android-engineer-1 | homecloud's sign-up endpoint | phone sign-up in the first-boot wizard |
| 4 | ⚙️ backend-engineer-1 | a signed release to deliver: the homecloud image or the phone ROM | the update server with staged rollouts and the device list · then the order station, once the server image, router image, signed ROM and USB pairing exist and we have the real devices |
| 6 | 🧪 qa-engineer-1 | a home that boots from the image | the plug-in and update sequences as nightly tests |
| 7 | 💬 prompt-engineer-1 | the redactor, and OpenClaw on the home server | the agents' workspaces in the image · then each agent's skills |
| 8 | ⚙️ backend-engineer-2 | a free slot | body on the server |
| 9 | 🛒 ecommerce-engineer-1 | a free slot | a reusable Medusa template · then the shop: order, accounts and payment · then the downloads page |
| 10 | 🤖 android-engineer-2 | phone sign-up | the watch and the TV on the signed-in phone |
| 11 | 🖥️ frontend-engineer-1 | wger's body screens | polish them in wger-react |
| 12 | ⚙️ backend-engineer-2, 🤖 android-engineer-2 | everything the owner uses every day | tap to pay |

product-manager-1, graphic-designer-1 and industrial-designer-1 work with the owner through handoffs, outside the five, when the owner has the attention. industrial-designer-1 waits on the owner's prototype prints.

## Rules

- One owner per repo, except `e2e/` and `host/` in platform, and `router/` in homecloud.
- Peers message each other's sessions directly about the contract they share, like devops-engineer-2 and android-engineer-1 on sign-up. The system-architect steps in only when a contract changes.
- A message for an instance that isn't running goes to the system-architect.
- A second instance of a speciality takes a slot only when its first instance is the bottleneck.
