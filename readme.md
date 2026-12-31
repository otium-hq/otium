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
2. **Personal details are redacted before a model provider sees them**, unless you opt out. First names stay readable ([how well](system_adr.md#65-we-build-our-own-redactor)).
3. **No closed part is load-bearing.** Anything closed can be swapped out without losing your data or your agent.
4. **OTIUM takes money only from the user.**
5. **Everything OTIUM writes is open source** (AGPL-3.0).

When they collide: feature parity, then open and hackable.

## Decisions

- [Features](features.md)
- [System ADR](system_adr.md)

# Diagrams
## Implementation Graph 🕸️

```mermaid
flowchart LR
    model_router --> agents
    homecloud --> agents
    homecloud --> mercury

    launcher3 --> rom
    openclaw_android --> rom
    brand --> rom

    brand --> shop
    brand --> dotfiles
    brand --> parts

    agents --> agent_apps
    rom --> phone_apps
    mercury --> setup

    platform
    temporary_forks

    subgraph agent_apps
        openclaw_designer
        wger
    end

    subgraph phone_apps
        mercury
        setup
        watch
        tv_launcher
        ntfy_android
    end

    subgraph parts
        desktop_tiles
        server_case
        tv_case
        speaker_base
        phone_case
    end

    subgraph pay_path
        pay_server
        pay_client
        catima
    end
```

> left is built first · each repo needs the ones its arrows come from

## Components 🧩

```mermaid
flowchart TD
    subgraph fairphone
        mercury
        element
        phone_node
    end

    subgraph framework_laptop
        laptop_node
    end

    subgraph router
        openwrt
    end

    subgraph framework_homelab
        synapse
        openclaw_gateway
        redactor
        speech
        home_assistant
        matter_server
        music_assistant
        snapserver
        apps
    end

    subgraph ai_server ["ai_server (optional)"]
        llama_cpp
    end

    subgraph pi_zero
        snapclient
    end

    mercury -- matrix --> synapse
    element -- matrix --> synapse
    phone_node -- wss --> openclaw_gateway
    laptop_node -- wss --> openclaw_gateway

    synapse -- matrix --> openclaw_gateway
    openclaw_gateway -- http --> apps
    openclaw_gateway -- http --> speech
    openclaw_gateway -- http --> home_assistant
    openclaw_gateway -- http --> redactor
    openclaw_gateway -- http --> llama_cpp
    openclaw_gateway -- https --> third_party_apis
    redactor -- https --> model_provider

    home_assistant -- wyoming --> speech
    home_assistant -- ws --> matter_server
    home_assistant -- http --> music_assistant
    music_assistant -- tcp --> snapserver
    snapserver -- tcp --> snapclient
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

```mermaid
flowchart TD
    model_provider
    redactor
    llama_cpp

    subgraph openclaw
        frontdesk
        assistant
        mind
        body
        finance
        engineer
    end

    frontdesk -- call report --> assistant
    assistant -- http --> llama_cpp
    assistant --> redactor
    redactor -- https --> model_provider

    assistant --> mind
    assistant --> body
    assistant --> finance
    assistant --> engineer
```

> tools: exec, browser, ha, nodes, amazon-cli, wger, new ones are MCP servers, so another agent can use them <br>
> skills: calendar, phone, concerts, email, plaid, privacy, pangram, audiobook <br>
> plugin: voice-call (inbound calls → frontdesk, no tools)

## Sequence

### Onboarding: order 🧭

```mermaid
sequenceDiagram
    actor user
    participant shop
    participant us
    participant namecheap
    participant devices

    user ->> shop: search for a name
    shop ->> namecheap: api: available? price?
    namecheap -->> shop: yes, $__
    user ->> shop: pick hardware + that name, internet provider + plan, pay once
    shop ->> user: your login: joe (from the first name, permanent, but the name people see can change anytime)
    shop ->> us: new order
    us ->> namecheap: api: make their account (their real details)
    us ->> namecheap: api: buy the name
    us ->> namecheap: browser agent: DDNS on, read the password
    us ->> devices: script: flash and pair them (the name, DDNS password, one-time enrol token)
    opt watch
        us ->> devices: manual: finish the watch's setup with external google services
        us ->> devices: script: install the OTIUM watch app, pair the watch with their phone
    end
    us ->> user: manual: ship
    namecheap ->> user: api: reset link, set your password, accept the terms
```

> devices: router, home server, phone, AI server (optional), watch (optional) <br>
> the order form asks for no password: the home makes one for every app in it, and the phone signs itself in <br>
> a new Samsung watch stays locked until a phone with Google services sets it up, and ours has microG; a factory reset locks it again

### Onboarding: plug in 🔌

```mermaid
sequenceDiagram
    actor user
    participant router
    participant namecheap
    participant home_server
    participant lets_encrypt
    participant ai_server
    participant phone

    Note over user,phone: router
    user ->> router: plug in

    Note over user,phone: home server
    user ->> home_server: plug in, with a cable to the router
    home_server ->> home_server: NixOS boots, each service makes its own secrets
    home_server ->> router: are you an OTIUM router?
    router -->> home_server: yes, and nobody has claimed me
    home_server ->> router: claim it: a random password that stays on the home server
    home_server ->> router: this home's Wi-Fi and settings, 80/443 go to the home server
    alt CGNAT
        home_server ->> home_server: a public IPv4 from the provider, else a WireGuard relay that ends here
    end
    home_server ->> namecheap: here is my address (DDNS)
    home_server ->> lets_encrypt: a certificate per SERVICE.DOMAIN
    opt AI server
        user ->> ai_server: plug in
        home_server ->> ai_server: route local models to it
    end

    Note over user,phone: phone, last
    user ->> phone: power on: language, Wi-Fi
    phone ->> home_server: enrol (one-time token)
    home_server ->> home_server: make one password, and the owner's account in every service with it
    user ->> phone: meanwhile: PIN, fingerprint
    home_server -->> phone: every app's sign-in, gateway pairing
    phone ->> user: one list of every app, by the name people know (Browser, Mail, Photos): waiting, in progress, done
    loop each app
        phone ->> phone: setup installs it and signs it in, under the cover
    end
    phone ->> phone: Mercury becomes the default assistant
    phone ->> phone: root for the phone's node and the owner
    home_server -->> phone: the same OpenClaw version it runs, signed
    phone ->> home_server: the node joins the gateway, ntfy push on
    home_server ->> user: Mercury says hello in the sheet on the home screen, and they talk right there
```

> the user only waits: certificates and app installs take a few minutes <br>
> the parts nobody opens (push, calendar sync, the phone's node) are one line in the list: "Connecting to your home" <br>
> every router of a model ships with the same image, Wi-Fi off, and can be claimed over the cable without a password; a factory reset makes it claimable again <br>
> the home server signs in only to a router that says it's ours, never to somebody else's <br>
> nobody has to know the password: the phone shows it behind the fingerprint, for signing in on a laptop <br>
> a PIN is required, because the fingerprint needs one <br>
> the cover shows no secrets, lifts for calls and emergencies, and has its own Stop button; it says "Your password stays in your home. We never see it." <br>
> the home keeps the password for apps that join later, readable by root only; changing it changes it everywhere and signs out every device <br>
> each service still makes its own keys for talking to the others: nobody types or sees those <br>
> the server repeats the address update whenever the address changes

### Talking to Mercury 💬

```mermaid
sequenceDiagram
    actor user
    participant mercury_app
    participant synapse
    participant agent
    participant element

    user ->> mercury_app: hold power or swipe from a corner, then ask
    mercury_app ->> synapse: a message in the owner's chat with Mercury
    synapse ->> agent: new message
    agent ->> synapse: the answer, whenever it's ready
    alt app still open
        synapse ->> mercury_app: the answer
    else closed, locked or offline
        synapse ->> element: a normal notification
    end
```

> one chat, two ways in: long tasks go on when the app is closed <br>
> English and Spanish, typed or spoken; a spoken question gets a spoken answer

### Chat keys 🔑

```mermaid
sequenceDiagram
    actor user
    participant phone
    participant home_server
    participant synapse
    participant agent

    Note over user,agent: once, at sign-up
    home_server ->> synapse: the user's chat keys, locked with the home password
    agent ->> synapse: its own keys, locked with a key only the home has
    synapse -->> phone: the locked keys
    phone ->> phone: setup enters the home password in Element, Mercury's app gets it too

    Note over user,agent: every message
    phone ->> synapse: encrypted
    synapse ->> agent: encrypted, and only the agent can read it
    agent ->> synapse: the answer, encrypted
    synapse ->> phone: encrypted

    Note over user,agent: a laptop
    user ->> synapse: sign in, then the home password once more: the old chats are back

    Note over user,agent: a new home password
    home_server ->> synapse: the same keys, locked with the new password

    Note over user,agent: after a power cut, a restore or an undone update
    agent ->> synapse: sign in as a new device, unlock the keys, go on
```

> every chat is encrypted, also the home's own messages, which come without OpenClaw <br>
> whoever makes a key of their own in Element keeps it: the home never replaces a person's keys, it only says that a new phone will ask for that one <br>
> old keys are never used again after a power cut or a restore: the phones have moved on, and couldn't read the answers <br>
> whoever gets into the home server can read along, because the agents' keys are there; an outside model sees what the agent asks it

### Browsing 🌐

```mermaid
flowchart LR
    you
    mercury

    subgraph phone
        phone_browser["Kromite"]
    end

    subgraph laptop
        laptop_browser["Chromium"]
    end

    subgraph home_server
        openclaw_browser["OpenClaw's own browser"]
        vault["Vaultwarden: every login"]
    end

    you -- browse --> phone_browser
    you -- browse --> laptop_browser
    mercury -- "with you, in the tabs you share, through OpenClaw's extension" --> laptop_browser
    mercury -- "errands, out of sight" --> openclaw_browser
    vault -- "fills in, behind your fingerprint" --> phone_browser
    vault -- "fills in" --> laptop_browser
    vault -- "fills in" --> openclaw_browser
```

> save a login once, on any of the three, and it fills in on all of them <br>
> the vault opens with the home's password: setup signs the phone in, the laptop asks once <br>
> what's in the vault, Mercury can use

### Who can do what 🔑

```mermaid
flowchart LR
    you -- ask --> mercury
    mercury -- "root, no questions" --> phone
    mercury -- "hand over" --> vulcan
    vulcan -- "root, no questions" --> home_server
    mercury -- "petty cash: no questions. more: only after your yes" --> shops
    strangers -- call --> janus["janus: no tools"]
    janus -- report --> mercury
```

> after a call to 911, every call rings through for 24 hours, on Do Not Disturb too: no screening, no forwarding to Janus. The phone's code sees to it, not Janus's prompt: a dispatcher may call back from any number <br>
> if a change breaks the home: NixOS goes back to the version before, data comes from the backup <br>
> why no guards in between: [ADR §8](system_adr.md)

### Onboarding: interviews, then the daily loop 🎙️

```mermaid
sequenceDiagram
    actor user
    participant assistant
    participant mind
    participant body
    participant your_data

    Note over user,your_data: assistant: the first minutes, "later" or "skip" is always fine
    assistant ->> user: your home is ready. Is Joe what I should call you?
    user -->> assistant: a name, every app shows it, the login stays
    assistant ->> user: what do you keep putting off?
    assistant ->> user: what does a good evening or weekend look like?
    assistant ->> user: one follow-up question
    assistant ->> your_data: save each answer
    assistant ->> user: two or three small things I could do now
    user -->> assistant: picks one
    assistant ->> user: done

    Note over user,your_data: day 2 and 3, "later" is always fine
    assistant ->> user: where should backups go?
    assistant ->> user: want me to screen all likely spam/scam calls?

    Note over user,your_data: the first time a task needs a paid service (Twilio, Pangram, ...)
    assistant ->> user: what it's for, what it costs, what the sign-up asks for
    assistant ->> user: open the sign-up in the home's browser, take over for the password and the card
    user ->> your_data: type the key into the home, never into the chat

    Note over user,your_data: the first time a topic needs a specialist, who goes on in a chat of their own

    Note over user,your_data: mind
    mind ->> assistant: read the basics
    mind ->> user: your framework/beliefs
    user -->> mind: answers
    mind ->> your_data: save prompt + memory

    Note over user,your_data: body
    body ->> assistant: read the basics
    body ->> user: values and goals
    user -->> body: answers
    body ->> your_data: save prompt + memory

    Note over user,your_data: every day after: something needs doing
    assistant ->> your_data: read goals, prompt, memory
    alt obvious course
        assistant ->> your_data: do it, log it
        assistant ->> user: briefing: what I handled
    else not obvious
        assistant ->> user: here is the choice, my take
        user ->> assistant: questions, thoughts
        assistant ->> user: options, trade-offs
        user ->> assistant: decision
        assistant ->> your_data: do it, log it, note why you chose
    end
```

> Use SOUL.md and USER.md openclaw conventions<br>
> what you choose makes more things obvious over time <br>
> the first time a kind of task sends something in your name, the assistant asks; after "always do this" it just does it <br>
> petty cash: a Privacy.com card with an amount you set, which the assistant spends without asking; anything beyond it needs your OK every time

### Moving in 📦

```mermaid
sequenceDiagram
    actor user
    participant mercury
    participant old_accounts
    participant old_phone
    participant home_server
    participant phone

    user ->> old_accounts: while waiting for the box: ask Google or Apple for an export

    Note over user,phone: after the first chat, "later" is always fine
    mercury ->> user: shall I bring your things over?
    user ->> phone: the old mail account, in the mail app
    user ->> home_server: the export
    home_server ->> home_server: contacts and calendar into radicale
    home_server ->> home_server: photos into immich, in the background
    user ->> old_phone: export texts and calls (SMS Import/Export)
    old_phone ->> phone: the file, import it
    mercury ->> user: briefing: what's here, what's still coming
```

> copy, never move: the old accounts and the old phone stay as they are until the user says otherwise <br>
> nothing passes through our servers <br>
> by hand, app by app: two-factor codes, WhatsApp, banks, eSIM <br>
> from an iPhone: iMessages can't move into the new phone's messages <br>
> later: passwords and passkeys, files, old mail

### Updates 🔄

```mermaid
sequenceDiagram
    participant gitlab
    participant platform
    participant home_server
    participant router
    participant phone
    participant f_droid_org as f-droid.org

    gitlab ->> platform: release: signed home cloud image,<br>router images, phone OTA, APKs
    platform ->> platform: stage it: our own home, then 1% → 10% → 50% → 100% of homes
    home_server ->> platform: a newer home cloud release for me?
    home_server ->> home_server: 3 to 5 am: copy the databases,<br>reboot into it, check every service,<br>on failure go back, data included
    home_server ->> router: flash its new OpenWrt image,<br>if the release changed it
    home_server ->> platform: result (version, pass or which service failed, anonymous)
    phone ->> platform: a newer OTA for me?
    phone ->> phone: install to the other slot, reboot (reverts if it won't boot)
    phone ->> platform: result (version, pass or fail)
    phone ->> platform: F-Droid: newer versions of our apps, installed silently
    phone ->> f_droid_org: F-Droid: newer versions of the others, installed silently
    platform ->> platform: a failed result halts the stage
```

> platform: ota.otium.run and fdroid.otium.run <br>
> F-Droid only updates silently what it's the installer of, so setup installs every app in F-Droid's name <br>
> NVIDIA updates its own firmware

### Backup 🛟

```mermaid
sequenceDiagram
    actor owner
    participant mercury
    participant vulcan
    participant home_server
    participant destination
    participant new_server

    mercury ->> owner: shall I set up your backup? about $7 per TB a month, by itself,<br>or a USB drive you keep elsewhere
    owner ->> mercury: yes
    mercury ->> vulcan: hand off: the backup and recovery plan
    alt online
        vulcan ->> owner: the link to the sign-up
        owner ->> destination: on your own phone: account, card, master key
        owner ->> home_server: type the master key into the home, never into the chat
        home_server ->> destination: make the storage and a key that can't delete for good,<br>then forget the master key
    else USB drive
        owner ->> home_server: plug it in
    end
    home_server ->> destination: first backup, read a file back
    home_server ->> owner: chat: backups go here now, again if that ever changes
    home_server ->> owner: recovery sheet: the phone keeps it, save a second copy<br>on paper or with someone you trust
    loop every hour
        home_server ->> destination: restic: what changed, while every app runs
    end
    opt a drive kept elsewhere
        mercury ->> owner: every month: time to fetch the drive
        owner ->> home_server: plug it in, the backup starts by itself
        home_server ->> owner: chat: done, you can take it away
    end
    opt backups stop
        home_server ->> owner: one message: since when, and why
    end

    Note over owner,new_server: the server is gone
    owner ->> new_server: plug it in, scan the recovery sheet
    new_server ->> destination: fetch the newest backup
    new_server ->> new_server: put the home's values and data back,<br>start every app
```

> history: 24 hourly, 30 daily, weekly for a year <br>
> the storage service keeps deleted copies for 30 days, and the home's key can't shorten that <br>
> never signed in to in the home's browser: from there an agent could close the account <br>
> a drive that stays plugged in doesn't have this protection <br>
> without the sheet and the phone, nobody can open the backup, us included

### Plugins 🧱

```mermaid
sequenceDiagram
    actor owner
    participant mercury
    participant vulcan
    participant home_server
    participant plugin_repo
    participant provider
    participant phone

    owner ->> mercury: add Jellyfin to my home
    mercury ->> vulcan: hand off
    alt somebody made a plugin for it
        vulcan ->> plugin_repo: read the flake at a pinned commit
        plugin_repo -->> vulcan: its containers, skills for one agent, phone apps, accounts it needs
        vulcan ->> home_server: add it to the home's own part
    else nobody did
        vulcan ->> home_server: write one into the home's own part
    end
    home_server ->> home_server: build our release + its own part, switch
    home_server ->> home_server: pull its pinned images,<br>each container makes its own secrets,<br>a cert per SERVICE.DOMAIN
    home_server ->> home_server: check every service, old and new
    alt a check fails
        home_server ->> home_server: roll back to the last generation
        mercury ->> owner: didn't work, nothing changed, and why
    end
    home_server ->> home_server: its skills into that one agent's workspace
    alt the owner has the account
        owner ->> mercury: paste the login
    else
        mercury ->> provider: sign up in the owner's name, with their OK
        provider -->> mercury: login
    end
    mercury ->> home_server: write the login, turn that service on
    opt it has phone apps
        home_server ->> phone: ntfy: add its F-Droid repo
        phone ->> phone: setup installs<br>the apps<br>and signs in
    end
    mercury ->> owner: ready

    Note over owner,phone: later, our next release
    home_server ->> home_server: build it + the home's own part
    alt that fails
        home_server ->> home_server: our release alone, the apps' data stays
        mercury ->> owner: what's missing for now, and why
        vulcan ->> home_server: repair the home's own part, switch
    end

    Note over owner,phone: later, a plugin's own update
    home_server ->> plugin_repo: newer commit? (nightly)
    mercury ->> owner: an update. install? (same switch, check, roll back)
    owner ->> mercury: remove it
    mercury ->> vulcan: hand off
    vulcan ->> home_server: drop it from the home's own part, switch,<br>its data stays until the owner deletes it
```

> the home's own part: plugins, and everything else Vulcan changes in the system for good; it's in the backup <br>
> settings that belong to an app or to the home's values (name, time zone) don't need it

### Movie Night 🍿

```mermaid
sequenceDiagram
    actor user
    participant voice_pe
    participant home_assistant
    participant speech
    participant openclaw
    participant llama_cpp
    participant doordash
    participant jellyfin as jellyfin (plugin)
    participant music_assistant

    Note over user,music_assistant: simple command
    user ->> voice_pe: "living room lights off"
    voice_pe ->> home_assistant: audio
    home_assistant ->> speech: whisper
    home_assistant ->> home_assistant: intent match, lights off
    home_assistant ->> speech: tts "done"
    speech ->> voice_pe: audio

    Note over user,music_assistant: complex command
    user ->> voice_pe: "thai themed movie night"
    voice_pe ->> home_assistant: audio
    home_assistant ->> speech: whisper
    home_assistant ->> openclaw: no intent match
    openclaw ->> llama_cpp: plan from memory (tastes)
    openclaw ->> doordash: browser: order favorite thai dish
    openclaw ->> jellyfin: queue ong bak
    openclaw ->> home_assistant: lights warm + dim
    openclaw ->> music_assistant: play thai spa
    openclaw ->> home_assistant: reply "movie night is set"
    home_assistant ->> speech: tts
    speech ->> voice_pe: audio
```

### Insurance Appeal 📄

```mermaid
sequenceDiagram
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

    user ->> openclaw: "fix my denied MRI claim"
    openclaw ->> paperless: EOB + bill pdfs
    paperless -->> openclaw: denial code

    Note over user,synapse: portal
    openclaw ->> insurer_portal: browser: log in
    insurer_portal ->> phone_node: sms code
    openclaw ->> phone_node: sms.search
    phone_node -->> openclaw: code
    openclaw ->> insurer_portal: claim status

    Note over user,synapse: call
    openclaw ->> twilio: voice-call
    twilio ->> insurer: dial, menus, hold
    insurer -->> openclaw: reason + ref number
    alt human needs you
        openclaw ->> twilio: bridge call to user
    end

    Note over user,synapse: appeal
    openclaw ->> paperless: appeal letter pdf
    openclaw ->> pangram: ai check
    openclaw ->> private_email: send appeal + pdf
    openclaw ->> radicale: deadline, follow-up +14d
    openclaw ->> synapse: summary, ref number, next steps
    synapse ->> user: notify
```

# Project Structure

## Repositories 📦

- `brand` 🎨 — shared look: logo, avatars, icons, fonts, wallpapers, season palettes
- `homecloud` ☁️ — the home cloud: the home server's NixOS image and the router's settings
- `model-router` 🧭 — picks the model, logs every attempt
- `platform` 🏗️ — our build host and delivery (S3 + CloudFront)
- `shop` 🛒 — otium.run: the vision and what you can buy, made from the `typescript-ecommerce-medusa` template
- `parts` 🪑 — everything we make or finish ourselves: walnut tiles, the server's painted case, the TV streamer's case, the speaker base, the case and the stand that come with every phone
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
- `catima` — loyalty cards, plus the pay wallet
- `hastty` — Home Assistant dashboards in the terminal
- `openscale` — reads the scale by itself, with the phone's screen off

### Forks we carry until upstream merges our change

- `wger-react` — wger's web UI: body composition metric types
- `openscale-sync` — goal: the phone sends every reading of the scale (from `openscale`) and of the blood pressure cuff to wger, not just weight
