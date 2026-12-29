# OTIUM 🏛️

![](https://img.shields.io/gitlab/pipeline-status/otium-hq/otium?branch=main&logo=gitlab)

## About

*Live leisurely.*

A self-hosted, open-source lifestyle ecosystem with one AI brain, built on OpenClaw 🦞. It routes work
between local and paid models and handles home, health, media and adulting through six agents: Mercury (assistant), Janus (front desk),
Minerva (mind), Atlas (body), Fiscus (finance) and Vulcan (engineer).

## Principles

The goal: a post-scarcity mono-app that handles the busy work of your life and maximizes your leisure.

1. **You own the agent and your data.** The canonical copy lives with you, exportable and deletable. The agent never works against you.
2. **Personal details are redacted before a model provider sees them**, unless you opt out ([how well](system_adr.md#65-we-build-our-own-redactor)).
3. **No closed part is load-bearing.** Anything closed can be swapped out without losing your data or your agent.
4. **OTIUM takes money only from the user.**
5. **Everything OTIUM writes is open source** (AGPL-3.0).

When they collide: feature parity, then open and hackable.

## Decisions

- [Features](features.md)
- [System ADR](system_adr.md)

# Diagrams
## Implementation Graph 🕸️

```plantuml
rectangle model_router
rectangle homecloud
rectangle launcher3
rectangle openclaw_android
rectangle brand

rectangle agents
rectangle rom

rectangle agent_apps #line.dashed {
    rectangle openclaw_designer
    rectangle wger
    rectangle epub_audiobook
}

rectangle phone_apps #line.dashed {
    rectangle mercury
    rectangle setup
    rectangle watch
    rectangle tv_launcher
    rectangle ntfy_android
}

rectangle website
rectangle dotfiles

rectangle parts #line.dashed {
    rectangle desktop_tiles
    rectangle server_case
    rectangle tv_case
    rectangle speaker_base
    rectangle phone_case
}

rectangle pay_path #line.dashed {
    rectangle pay_server
    rectangle pay_client
    rectangle catima
}

rectangle platform
cloud temporary_forks

model_router -d- agents
homecloud -d- agents
homecloud -d- mercury
launcher3 -d- rom
openclaw_android -d- rom
brand -d- rom
brand -d- website
brand -d- dotfiles
brand -d- parts
agents -d- agent_apps
rom -d- phone_apps
mercury -d- setup

openclaw_designer -[hidden]d- wger
wger -[hidden]d- epub_audiobook
watch -[hidden]d- tv_launcher
setup -[hidden]d- ntfy_android
desktop_tiles -[hidden]d- server_case
server_case -[hidden]d- tv_case
tv_case -[hidden]d- speaker_base
speaker_base -[hidden]d- phone_case
pay_server -[hidden]d- pay_client
pay_client -[hidden]d- catima
```

> top is built first · each repo needs the ones above it

## Components 🧩

```plantuml
rectangle fairphone #line.dashed {
    rectangle mercury
    rectangle element
    rectangle phone_node
}
rectangle framework_laptop #line.dashed {
    rectangle laptop_node
}
rectangle router #line.dashed {
    rectangle openwrt
}

rectangle framework_homelab #line.dashed {
    rectangle synapse
    rectangle openclaw_gateway
    rectangle redactor
    rectangle speech
    rectangle home_assistant
    rectangle matter_server
    rectangle music_assistant
    queue snapserver
    collections apps
}

rectangle "ai_server (optional)" as ai_server #line.dashed {
    person llama_cpp
}
rectangle pi_zero #line.dashed {
    rectangle snapclient
}
cloud model_provider
cloud third_party_apis

mercury -d- synapse: matrix
element -d- synapse: matrix
phone_node -d- openclaw_gateway: wss
laptop_node -d- openclaw_gateway: wss
synapse -r- openclaw_gateway: matrix
openclaw_gateway -d- apps: http
openclaw_gateway -d- speech: http
openclaw_gateway -d- home_assistant: http
openclaw_gateway -d- redactor: http
openclaw_gateway -d- llama_cpp: http
openclaw_gateway -d- third_party_apis: https
redactor -d- model_provider: https
home_assistant -l- speech: wyoming
home_assistant -d- matter_server: ws
home_assistant -d- music_assistant: http
music_assistant -d- snapserver: tcp
snapserver -d- snapclient: tcp
```
> router: ASUS BT8 or GL iNet Flint 3 <br>
> ai_server: a DGX Spark, ASUS Ascent GX10 or Dell Pro Max with GB10 <br>
> llama_cpp: on the AI server, or on a home server with enough memory; homes with neither use model_provider <br>
> movies, music and audiobook servers come as plugins <br>
> apps: immich, paperless, radicale, wger, pay_server, ntfy, fdroid <br>
> every web address in the home goes through caddy <br>
> mercury: the phone's default assistant, a quick way into the owner's chat with Mercury; it only speaks Matrix, so the agent behind it can be swapped <br>
> phone_node: lets Mercury control the phone, with root <br>
> model_provider: each family's hosted sibling, behind the redactor <br>
> third_party_apis: plaid, twilio, privacy, pangram, private_email, ticketmaster

## OpenClaw 🦞

```plantuml
rectangle openclaw #line.dashed {
    rectangle assistant
    rectangle mind
    rectangle body
    rectangle finance
    rectangle engineer
    rectangle frontdesk
}
person llama_cpp
rectangle redactor
person model_provider

assistant -l- llama_cpp: http
assistant -u- redactor
redactor -u- model_provider: https
assistant -d- mind
assistant -d- body
assistant -d- finance
assistant -d- engineer
frontdesk -u- assistant: call report
```

> tools: exec, browser, ha, nodes, amazon-cli, new ones are MCP servers, so another agent can use them <br>
> skills: calendar, phone, concerts, email, plaid, privacy, pangram, audiobook, wger <br>
> plugin: voice-call (inbound calls → frontdesk, no tools)

## Sequence

### Onboarding: order 🧭

```plantuml
actor user
participant website
participant us
participant namecheap
participant devices

user -> website: search for a name
website -> namecheap: api: available? price?
namecheap --> website: yes, $__
user -> website: pick hardware + that name, internet provider + plan, pay once
website -> user: your login: joe (from the first name; permanent, but the name people see can change anytime)
website -> us: new order
us -> namecheap: api: make their account (their real details)
us -> namecheap: api: buy the name
us -> namecheap: browser agent: DDNS on, read the password
us -> devices: script: flash and pair them (the name, DDNS password, one-time enrol token)
opt watch
    us -> devices: manual: finish the watch's setup with external google services
    us -> devices: script: install the OTIUM watch app, pair the watch with their phone
end
us -> user: manual: ship
namecheap -> user: api: reset link, set your password, accept the terms
```

> devices: router, home server, phone, AI server (optional), watch (optional) <br>
> no form asks for a password: the home server makes one per app, and the phone signs itself in <br>
> a new Samsung watch stays locked until a phone with Google services sets it up, and ours has microG; a factory reset locks it again

### Onboarding: plug in 🔌

```plantuml
actor user
participant router
participant namecheap
participant home_server
participant lets_encrypt
participant ai_server
participant phone

== router ==
user -> router: plug in
router -> router: forward 80/443 to the home server
alt CGNAT
    home_server -> home_server: a public IPv4 from the provider, else a WireGuard relay that ends here
end

== home server ==
user -> home_server: plug in
home_server -> home_server: NixOS boots; each service makes its own secrets
home_server -> router: this home's Wi-Fi and settings
home_server -> namecheap: here is my address (DDNS)
home_server -> lets_encrypt: a certificate per <service>.<domain>
home_server -> home_server: make the owner's account in every service
opt AI server
    user -> ai_server: plug in
    home_server -> ai_server: route local models to it
end

== phone, last ==
user -> phone: power on: language, Wi-Fi, PIN, fingerprint
phone -> home_server: enrol (one-time token)
home_server --> phone: every app's sign-in, gateway pairing
phone -> user: a progress screen covers the rest
loop each app
    phone -> phone: setup installs it and signs it in, under the cover
end
phone -> phone: Mercury becomes the default assistant
phone -> phone: root for the phone's node and the owner
phone -> home_server: the node joins the gateway; ntfy push on
home_server -> user: Mercury says hello in Element
```

> the user only waits: certificates and app installs take a few minutes <br>
> the cover shows no secrets, lifts for calls and emergencies, and has its own Stop button; it says "Your passwords were created here. We never saw them." <br>
> the server repeats the address update whenever the address changes

### Talking to Mercury 💬

```plantuml
actor user
participant mercury_app
participant synapse
participant agent
participant element

user -> mercury_app: hold power or swipe from a corner, then ask
mercury_app -> synapse: a message in the owner's chat with Mercury
synapse -> agent: new message
agent -> synapse: the answer, whenever it's ready
alt app still open
    synapse -> mercury_app: the answer
else closed, locked or offline
    synapse -> element: a normal notification
end
```

> one chat, two ways in: long tasks go on when the app is closed <br>
> English and Spanish, typed or spoken; a spoken question gets a spoken answer

### Onboarding: interviews, then the daily loop 🎙️

```plantuml
actor user
participant assistant
participant mind
participant body
database your_data

== assistant: the first minutes, "later" or "skip" is always fine ==
assistant -> user: your home is ready. Is Joe what I should call you?
user --> assistant: a name; every app shows it, the login stays
assistant -> user: what do you keep putting off?
assistant -> user: what does a good evening or weekend look like?
assistant -> user: one follow-up question
assistant -> your_data: save each answer
assistant -> user: two or three small things I could do now
user --> assistant: picks one
assistant -> user: done

== day 2 and 3, "later" is always fine ==
assistant -> user: where should backups go?
assistant -> user: want me to screen all likely spam/scam calls?

== the first time a task needs a paid service (Twilio, Pangram, ...) ==
assistant -> user: what it's for, what it costs, what the sign-up asks for
assistant -> user: open the sign-up in the home's browser; take over for the password and the card
user -> your_data: type the key into the home, never into the chat

== the first time a topic needs a specialist, who goes on in a chat of their own ==
== mind ==
mind -> assistant: read the basics
mind -> user: your framework/beliefs
user --> mind: answers
mind -> your_data: save prompt + memory

== body ==
body -> assistant: read the basics
body -> user: values and goals 
user --> body: answers
body -> your_data: save prompt + memory

== every day after: something needs doing ==
assistant -> your_data: read goals, prompt, memory
alt obvious course
    assistant -> your_data: do it, log it
    assistant -> user: briefing: what I handled
else not obvious
    assistant -> user: here is the choice, my take
    user -> assistant: questions, thoughts
    assistant -> user: options, trade-offs
    user -> assistant: decision
    assistant -> your_data: do it, log it, note why you chose
end
```

> Use SOUL.md and USER.md openclaw conventions<br>
> what you choose makes more things obvious over time <br>
> the first time a kind of task spends money or sends something in your name, the assistant asks; after "always do this" it just does it, except with money: that needs the owner's OK every time

### Moving in 📦

```plantuml
actor user
participant mercury
participant old_accounts
participant old_phone
participant home_server
participant phone

user -> old_accounts: while waiting for the box: ask Google or Apple for an export
== after the first chat, "later" is always fine ==
mercury -> user: shall I bring your things over?
user -> phone: the old mail account, in the mail app
user -> home_server: the export
home_server -> home_server: contacts and calendar into radicale
home_server -> home_server: photos into immich, in the background
user -> old_phone: export texts and calls (SMS Import/Export)
old_phone -> phone: the file; import it
mercury -> user: briefing: what's here, what's still coming
```

> copy, never move: the old accounts and the old phone stay as they are until the user says otherwise <br>
> nothing passes through our servers <br>
> by hand, app by app: two-factor codes, WhatsApp, banks, eSIM <br>
> from an iPhone: iMessages can't move into the new phone's messages <br>
> later: passwords and passkeys, files, old mail

### Updates 🔄

```plantuml
participant gitlab
participant platform
participant home_server
participant router
participant phone
participant "f-droid.org" as f_droid_org

gitlab -> platform: release: signed home cloud image, \nrouter images, phone OTA, APKs
platform -> platform: stage it: our own home, then 1% → 10% → 50% → 100% of homes
home_server -> platform: a newer home cloud release for me?
home_server -> home_server: 3 to 5 am: copy the databases,\nreboot into it, check every service; \non failure go back, data included
home_server -> router: flash its new OpenWrt image, \nif the release changed it
home_server -> platform: result (version, pass or which service failed; anonymous)
phone -> platform: a newer OTA for me?
phone -> phone: install to the other slot, reboot (reverts if it won't boot)
phone -> platform: result (version, pass or fail)
phone -> platform: F-Droid: newer versions of our apps, installed silently
phone -> f_droid_org: F-Droid: newer versions of the others, installed silently
platform -> platform: a failed result halts the stage
```

> platform: ota.otium.run and fdroid.otium.run <br>
> F-Droid only updates silently what it's the installer of, so setup installs every app in F-Droid's name <br>
> NVIDIA updates its own firmware

### Backup 🛟

```plantuml
actor owner
participant mercury
participant vulcan
participant home_server
participant destination
participant new_server

mercury -> owner: shall I set up your backup? about $7 per TB a month, by itself; \nor a USB drive you keep elsewhere
owner -> mercury: yes
mercury -> vulcan: hand off: the backup and recovery plan
vulcan -> destination: opens the sign-up in the home's browser
owner -> destination: takes over for the password and the card
vulcan -> home_server: the storage key, or the drive that's plugged in
home_server -> destination: first backup, read a file back
home_server -> owner: chat: backups go here now; again if that ever changes
home_server -> owner: recovery sheet: the phone keeps it; save a second copy \nin a password manager or with someone you trust
loop every hour
    home_server -> destination: restic: what changed, while every app runs
end
opt a drive kept elsewhere
    mercury -> owner: every month: time to fetch the drive
    owner -> home_server: plug it in; the backup starts by itself
    home_server -> owner: chat: done, you can take it away
end
opt backups stop
    home_server -> owner: one message: since when, and why
end
== the server is gone ==
owner -> new_server: plug it in, scan the recovery sheet
new_server -> destination: fetch the newest backup
new_server -> new_server: put the home's values and data back, \nstart every app
```

> history: 24 hourly, 30 daily, weekly for a year <br>
> the storage service keeps deleted copies for 30 days, so nobody who gets the key can wipe the backup <br>
> without the sheet and the phone, nobody can open the backup, us included

### Plugins 🧱

```plantuml
actor owner
participant mercury
participant home_server
participant plugin_repo
participant provider
participant phone

owner -> mercury: install <plugin repo>
mercury -> plugin_repo: read the flake at a pinned commit
plugin_repo --> mercury: its containers, skills for one agent, phone apps, accounts it needs
mercury -> owner: what it runs and needs; full trust. \npress the power button if you want it
mercury -> home_server: propose the repo at that commit
owner -> home_server: press the power button
home_server -> owner: its page: the repo, the commit, what it will run
owner -> home_server: tap Install
home_server -> home_server: add the flake input, switch
home_server -> home_server: pull its pinned images; \neach container makes its own secrets; \na cert per <service>.<domain>
home_server -> home_server: check every service, old and new
alt a check fails
    home_server -> home_server: roll back to the last generation
    mercury -> owner: didn't work, rolled back, nothing changed
end
home_server -> home_server: its skills into that one agent's workspace
alt the owner has the account
    owner -> mercury: paste the login
else
    mercury -> provider: sign up in the owner's name, with their OK
    provider --> mercury: login
end
mercury -> home_server: write the login, turn that service on
opt it has phone apps
    home_server -> phone: ntfy: add its F-Droid repo
    phone -> phone: setup installs \nthe apps \nand signs in
end
mercury -> owner: ready
== later ==
home_server -> plugin_repo: newer commit? (nightly)
mercury -> owner: an update. install? (same switch, check, roll back)
owner -> mercury: remove it
mercury -> home_server: drop the input, switch; its data stays until the owner deletes it
```

### Movie Night 🍿

```plantuml
actor user
participant voice_pe
participant home_assistant
participant speech
participant openclaw
participant llama_cpp
participant doordash
participant "jellyfin (plugin)" as jellyfin
participant music_assistant

== simple command ==
user -> voice_pe: "living room lights off"
voice_pe -> home_assistant: audio
home_assistant -> speech: whisper
home_assistant -> home_assistant: intent match, lights off
home_assistant -> speech: tts "done"
speech -> voice_pe: audio

== complex command ==
user -> voice_pe: "thai themed movie night"
voice_pe -> home_assistant: audio
home_assistant -> speech: whisper
home_assistant -> openclaw: no intent match
openclaw -> llama_cpp: plan from memory (tastes)
openclaw -> doordash: browser: order favorite thai dish
openclaw -> jellyfin: queue ong bak
openclaw -> home_assistant: lights warm + dim
openclaw -> music_assistant: play thai spa
openclaw -> home_assistant: reply "movie night is set"
home_assistant -> speech: tts
speech -> voice_pe: audio
```

### Insurance Appeal 📄

```plantuml
actor user
participant openclaw
participant paperless
participant insurer_portal
participant phone_node
participant twilio
participant insurer
participant pangram
participant private_email
participant radicale
participant synapse

user -> openclaw: "fix my denied MRI claim"
openclaw -> paperless: EOB + bill pdfs
paperless --> openclaw: denial code

== portal ==
openclaw -> insurer_portal: browser: log in
insurer_portal -> phone_node: sms code
openclaw -> phone_node: sms.search
phone_node --> openclaw: code
openclaw -> insurer_portal: claim status

== call ==
openclaw -> twilio: voice-call
twilio -> insurer: dial, menus, hold
insurer --> openclaw: reason + ref #
alt human needs you
    openclaw -> twilio: bridge call to user
end

== appeal ==
openclaw -> paperless: appeal letter pdf
openclaw -> pangram: ai check
openclaw -> private_email: send appeal + pdf
openclaw -> radicale: deadline, follow-up +14d
openclaw -> synapse: summary, ref #, next steps
synapse -> user: notify
```

# Project Structure

## Repositories 📦

- `brand` 🎨 — shared look: logo, avatars, icons, fonts, wallpapers, season palettes
- `homecloud` ☁️ — the home cloud: the home server's NixOS image and the router's settings
- `model-router` 🧭 — picks the model, logs every attempt
- `platform` 🏗️ — our build host and delivery (S3 + CloudFront)
- `website` 🌐 — otium.run: the vision and the order form
- `parts` 🪑 — everything we make or finish ourselves: walnut tiles, the server's painted case, the TV streamer's case, the speaker base, the phone case
- `rom` 📱 — Otium mobile OS: LineageOS + microG fork
- `dotfiles` 🐚 — laptop
- `agents` 🦞 — OpenClaw agent workspaces + skills
- `openclaw-designer` 🖌️ — design agent for Open Design
- `mercury` 🐦 — the phone's default assistant, over Matrix
- `openclaw-android` 🦞 — lets Mercury control the phone; built into `rom`
- `tv-launcher`, `watch`, `setup`, `ntfy-android` 🤖 — phone apps built on `rom`
- `pay-server`, `pay-client` 💳 — pay path

### Hard forks we maintain

- `launcher3` — LineageOS launcher
- `wger` — workout and body metrics
- `epub-audiobook` — epub to audiobook
- `catima` — loyalty cards, plus the pay wallet
- `hastty` — Home Assistant dashboards in the terminal

### Forks we carry until upstream merges our change

- `wger-react` — wger's web UI: body composition metric types
- `openscale-sync` — goal: the phone sends every scale and blood pressure cuff reading to wger, not just weight
