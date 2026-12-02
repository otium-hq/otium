# OTIUM 🏛️

## About

*Live leisurely.*

A self-hosted, open-source lifestyle ecosystem with one AI brain, built on OpenClaw 🦞. It runs on
local models and handles home, health, media and adulting through four sub-agents: mind, body,
engineer and assistant. Everything is open source, forked when needed to match the best products on the market.

- 🐍 Python: wger fork, scripts, skills
- 🤖 Kotlin: watch, launchers
- 📜 Ansible: tower and mini

## Decisions

- [System ADR](system_adr.md): values and hard invariants

# Diagrams

## Network & Hardware 🔌

```plantuml
cloud internet
node isp_modem
node openwrt_router

rectangle lan #line.dashed {
    node "tower\nryzen 9 3950x · 64 gb · 2x rtx 3060" as tower
    node "mini_pc\nstrix halo · 128 gb" as mini_pc
    node "pi5_tv\nlineage tv" as pi5_tv
    node lg_c5
    rectangle room #line.dashed {
        node voice_pe
        node pi_zero
        node edifier
    }
    node esphome_bt_proxy
    node renpho_scale
    node ad_cuff
}

rectangle roaming #line.dashed {
    node laptop
    node "phone\nlineage + microg" as phone
    node galaxy_watch
}

internet -d- isp_modem
isp_modem -d- openwrt_router: bridge
openwrt_router -d- tower
openwrt_router -d- mini_pc
openwrt_router -d- pi5_tv
openwrt_router -d- room
openwrt_router -d- esphome_bt_proxy
pi5_tv -d- lg_c5: hdmi
voice_pe -r- edifier: aux
pi_zero -l- edifier: usb
esphome_bt_proxy -d- renpho_scale: ble
esphome_bt_proxy -d- ad_cuff: ble
roaming -u- internet: wifi / lte
```
> Split DNS: `*.juno.casa` resolves to the tower at home and to the static IP away.

## Deployment 🚀

```plantuml
cloud third_party_apis

rectangle tower #line.dashed {
    rectangle caddy
    rectangle home_assistant
    rectangle music_assistant
    queue snapserver
    rectangle speech
    collections media
    collections acquire
    rectangle wger
    collections life
}

rectangle mini_pc #line.dashed {
    person ollama
    rectangle openclaw_gateway
}

rectangle laptop #line.dashed {
    rectangle laptop_node
}

rectangle phone #line.dashed {
    rectangle phone_node
}

openclaw_gateway -l- ollama: http
openclaw_gateway -u- caddy: https
openclaw_gateway -r- third_party_apis: https
laptop_node -u- openclaw_gateway: wss
phone_node -u- openclaw_gateway: wss
caddy -- home_assistant: http
caddy -- media: http
caddy -- acquire: http
caddy -- wger: http
caddy -- life: http
home_assistant -- speech: wyoming
home_assistant -- music_assistant: http
music_assistant -- snapserver: tcp
```
> media: jellyfin, navidrome, audiobookshelf <br>
> acquire: radarr, sonarr, lidarr, lazylibrarian, bazarr, prowlarr, sabnzbd <br>
> life: paperless, synapse, radicale, syncthing <br>
> third_party_apis: plaid, twilio, privacy, pangram, private_email, bandsintown, ticketmaster

## OpenClaw 🦞

```plantuml
rectangle openclaw #line.dashed {
    rectangle main
    rectangle mind
    rectangle body
    rectangle engineer
    rectangle assistant
}
person ollama

main -l- ollama: http
main -d- mind
main -d- body
main -d- engineer
main -d- assistant
```
> tools: exec, browser, ha, nodes <br>
> skills: arr, concerts, email, plaid, privacy, pangram, audiobook <br>
> plugin: voice-call

## Sequence

### Movie Night 🍿

```plantuml
actor user
participant voice_pe
participant home_assistant
participant speech
participant openclaw
participant ollama
participant doordash
participant jellyfin
participant radarr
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
openclaw -> ollama: plan from memory (tastes)
openclaw -> doordash: browser: order favorite thai dish
openclaw -> jellyfin: has ong bak?
jellyfin --> openclaw: no
openclaw -> radarr: add ong bak
openclaw -> home_assistant: lights warm + dim
openclaw -> music_assistant: play thai spa (navidrome)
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

- [`playbooks`](../playbooks) 📜 — Ansible for the tower and mini
- [`dotfiles`](../dotfiles) 🐚 — laptop
- [`agents`](../agents) 🦞 — OpenClaw workspace: sub-agent SOUL.md files + skills
- [`wger`](../wger) 🐍 — fork: watch ingest, body metrics, history import
- [`epub-audiobook`](../epub-audiobook) 🐍 — epub → m4b with local TTS
- [`body-ble`](../body-ble) 📡 — ESPHome: RENPHO Nova scale + A&D cuff
- [`watch`](../watch) 🤖 — Wear OS watch face + sensor capture
- [`launcher`](../launcher) 🤖 — Android phone launcher
- [`tv-launcher`](../tv-launcher) 🤖 — Android TV launcher
- [`icons`](../icons) 🎨 — icon sets
