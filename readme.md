# OTIUM 🏛️

## About

*Live leisurely.*

A self-hosted, open-source lifestyle ecosystem with one AI brain, built on OpenClaw 🦞. It runs on
local models and handles home, health, media and adulting through five agents: Mercury (assistant), Janus (front desk),
Minerva (mind), Atlas (body) and Vulcan (engineer). 


## Decisions

- [System ADR](system_adr.md): Doesnt exist yet

# Diagrams
## Implemntation Graph

## Deployment 🚀

```plantuml
cloud third_party_apis

rectangle GL_iNET_Flint3_router #line.dashed {
  rectangle  openwrt
}

rectangle framework_homelab #line.dashed {
    rectangle product {
      rectangle caddy
      rectangle home_assistant
      rectangle music_assistant
      queue snapserver
      rectangle speech
      collections media
      collections acquire
      rectangle wger
      rectangle open_wearables
      database garage
      collections life
      rectangle matter_server
      rectangle pay_server
    }
    rectangle platform {
      collections fdroid
    }
}

rectangle dgx_spark #line.dashed {
    person ollama
    rectangle openclaw_gateway
}

rectangle pi_zero #line.dashed {
    rectangle snapclient
}

rectangle framework_laptop #line.dashed {
    rectangle laptop_node
}

rectangle fairphone #line.dashed {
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
caddy -- open_wearables: http
caddy -- garage: s3
caddy -- life: http
caddy -- pay_server: http
caddy -- fdroid: file
home_assistant -- speech: wyoming
home_assistant -- music_assistant: http
home_assistant -- matter_server: ws
music_assistant -- snapserver: tcp
snapclient -u- snapserver: tcp
```

> media: jellyfin, navidrome, audiobookshelf <br>
> acquire: radarr, sonarr, lidarr, lazylibrarian, bazarr, prowlarr, sabnzbd <br>
> life: paperless, synapse, radicale <br>
> third_party_apis: deepseek, plaid, twilio, privacy, pangram, private_email, bandsintown, ticketmaster

## OpenClaw 🦞

```plantuml
rectangle openclaw #line.dashed {
    rectangle assistant
    rectangle mind
    rectangle body
    rectangle engineer
    rectangle frontdesk
}
person ollama
person deepseek

assistant -l- ollama: http
assistant -u- deepseek: https
assistant -d- mind
assistant -d- body
assistant -d- engineer
frontdesk -u- assistant: call report
```

> tools: exec, browser, ha, nodes <br>
> skills: arr, concerts, email, plaid, privacy, pangram, audiobook <br>
> plugin: voice-call (inbound calls → frontdesk, no tools)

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
TBD
