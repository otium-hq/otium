# System ADR

Principles: see [`readme.md`](readme.md#principles). Diagrams: see [`readme.md`](readme.md).

An entry earns its place only if all three hold:

1. **Reach:** it binds more than one repo, or the whole system.
2. **Real alternatives:** a sane person could have picked differently.
3. **Invisible:** you can't tell why from the code or the readmes.

Entries hold the why; the readmes hold the how.

Each entry: the decision as its title, then *Why*, *Rejected*, *Reopen if*.

### §1. OpenClaw is the agent runtime

*Why.* Gateway, phone and laptop nodes, skills, browser and voice calls already exist. Building our own means rebuilding all of it.
*Rejected.* Our own runtime.
*Reopen if.* Upstream goes closed or stops taking our changes.

### §1.5 The agent has petty cash; spending more requires the owner ok, as code not prompt

*Why.* The magic is that a goal just gets done: "movie night" ends with dinner ordered, not with a question about paying for it. The petty cash is a Privacy.com card with an amount the owner sets, so the card itself declines what goes over it, whatever the agent was told or tricked into. That only holds while the agent has the card and not the API key, which can raise the limit.
*Rejected.* The owner's OK for every purchase. A limit written in the prompt (a poisoned page can talk the agent out of it).
*Reopen if.* Privacy.com drops cards with a spending limit.

### §2. The phone runs LineageOS + microG, with KernelSU root

*Why.* The agents need root to act on the phone. microG keeps apps that expect Google working without a Google account. LineageOS supports the Fairphone.
*Rejected.* GrapheneOS (refuses root by design, no microG). /e/OS (a LineageOS fork with its own cloud: we'd fork a fork).
*Reopen if.* KernelSU or LineageOS drops our phone.

### §3. Push goes over UnifiedPush; ntfy is the only distributor

*Why.* Principle 3: Google's push (FCM) would make a closed part load-bearing. ntfy is self-hosted.
*Rejected.* FCM through microG.
*Reopen if.* UnifiedPush adoption stalls and the apps we ship drop it.

### §4. Apps come from the OTIUM F-Droid repo and f-droid.org

*Why.* F-Droid builds from source.
*Rejected.* Play Store (needs a Google account). Aurora Store (anonymous Play access, against Google's terms, breaks often).
*Reopen if.* f-droid.org won't take our apps: then only our repo.

### §5. You talk to the agents in Element, over our own Synapse, end-to-end encrypted; engineer sessions working as a coding team use the OpenClaw app

*Why.* Matrix is open and self-hosted, and bridges other messengers into one inbox. Every chat is encrypted, because that's what Element expects and what people expect from a home they own. The home password opens a person's chat keys, so nobody has a recovery key to look after: the home makes the keys, setup opens them on the phone, and a new home password locks them anew. It keeps the messages from whoever gets the database, a backup or the traffic. It doesn't keep them from whoever gets into the home server, because the agents' keys are there. The OpenClaw app is for engineering sessions: it has the best UX for interactive coding.
*Rejected.* No encryption (Element shows "Not encrypted" in every chat, and keeping it off takes workarounds in the front door). A recovery key of its own (one more thing to keep, and losing it loses the chats). Signal (no self-hosted server for bots). SMS. Our own chat app.
*Reopen if.* The bridges stop working for the messengers people use, or an agent can't get its keys back by itself after a power cut.

### §6. A hosted model does the heavy thinking

*Why.* Local models aren't smart enough for everything, and people will always want a smart escape hatch.
*Rejected.* Local only (too weak today).
*Reopen if.* Local models catch up.

### §6.5. We build our own redactor

*Why.* Principle 2 puts a redactor on every hosted turn, so it has to be fast, keep the context clean, and put the real values back exactly; none we tried did all three.
*Bar.* Zero leaks for the family's own surnames (one that's also a normal word, like Cook, only when it has a capital) and for a published list of formats (cards, bank accounts, IDs, phones, keys), each with its own test. First names go out as they are: alone they give nobody away, and the model needs to know who's who. For other formats and names it has never seen, we publish the miss rate: no redactor can promise zero there.
*Rejected.* Hosted, unredacted (breaks principle 2). Presidio as the redactor (polluted the context, slowed turns).
*Reopen if.* Someone makes a better redactor.

### §7. Classify, route and gate with a decision model first

*Why.* Small, local and fast. A chat model is slow and costly for a yes/no.
*Rejected.* A chat model for everything.
*Reopen if.* The evals show the decision model can't beat a small chat model.

### §8. The agents get full access; what they can break, we can bring back

*Why.* An assistant that asks before every command is one nobody uses. Vulcan has root on the home server and Mercury on the phone, without a reviewer. A poisoned email or page could misuse that, and the owner accepts it. What limits the damage sits outside the agents: NixOS rolls back, deleted backups stay for 30 days, and spending needs the owner's yes (§1.5).
*Rejected.* A second model that reviews each command (refuses pipes and scripts, stops at every sudo). A list of allowed commands or settings (every new wish waits for us). A separate box for Mercury's shell (he can ask Vulcan, who has root).
*Reopen if.* An injection does real harm, or before we sell to the first stranger.

### §9. Upstream first; fork only when a change doesn't belong upstream or is refused

*Why.* A fork costs maintenance forever, and upstream work grows the wider FOSS ecosystem.
*Rejected.* Fork by default.
*Reopen if.* Never: this is how we work with every project.

### §10. Tap to pay: pay-server keeps the master key; the phone gets keys that each work for one tap

*Why.* A key pulled off a stolen or rooted phone is worth one tap, and the server can revoke the card.
*Rejected.* The card's master key on the phone (the Visa CVN18 profile): whoever extracts it makes unlimited taps.
*Reopen if.* A real issuer takes over and hands us its own key model.

### §11. OpenClaw's gateway always runs on the home server; the models run where the owner chooses

*Why.* The gateway needs no GPU, so no home has to buy an AI box to have OpenClaw. The owner picks where the models run by what they value (privacy, cost, speed): a paid online model behind the redactor, the home server itself with enough memory, or an optional AI server (a DGX Spark today), which clusters for bigger models. We offer the home server as a place for models once it passes a test on a real Framework Desktop.
*Rejected.* The gateway on the AI server (makes it mandatory, and a box we'd configure by hand). One fixed place for the models (some owners can afford more memory but not an AI server).
*Reopen if.* The home server can't run its apps and a model at once.

### §12. wger is the one health store

*Why.* Only our watch and openScale feed health data, and our wger fork already stores every metric they send. One store, no sync between two.
*Rejected.* A wearables aggregator (connects other vendors' devices, which we don't support). Our own store on FHIR (rebuilds wger's exercises, plans and food).
*Reopen if.* We support other vendors' wearables.

### §13. Every box we run, the home server and our build host, runs NixOS from one flake; Ansible goes. The DGX Spark stays on DGX OS

*Why.* The appliance has to be plug and play: atomic updates and one-step rollback for owners who never open a shell. Our build host is also our first home server, so we run the product ourselves. NVIDIA tunes DGX OS for the Spark, so we leave it alone.
*Rejected.* Debian with Ansible (no rollback, drifts). An image-based OS like Fedora CoreOS (also a rewrite, fewer ready-made service modules). Nix next to Ansible (two config systems). NixOS on the Spark (community-run support, loses NVIDIA's tuning).
*Reopen if.* NixOS can't run a service we need.

### §14. GitLab is the source; GitHub only mirrors and carries upstream PRs

*Why.* GitLab's CI/CD API is the strongest, our runner is registered against it, and in our experience it has fewer outages and security problems than GitHub.
*Rejected.* GitHub as the source.
*Reopen if.* GitLab's CI or uptime falls behind.

### §15. A home is reached over IPv4: its own public address, then one from its provider, then an optional WireGuard relay like Hoppy

*Why.* The relay gives the home a real public address while TLS still ends at home, so the relay can't read traffic and swaps out easily. The tunnel ends on the server, where Nix declares it and can roll it back. The relay is only the way in: what the home asks for itself takes its normal line, because relays limit monthly data. IPv4 only, because Namecheap's dynamic DNS can't update IPv6; phones on IPv6-only networks still reach IPv4 through their carrier.
*Rejected.* IPv6 first (Namecheap's dynamic DNS is IPv4 only, and a second DNS provider means another account). Cloudflare Tunnel (Cloudflare ends TLS and reads everything). A relay we run (we'd be load-bearing). The tunnel on the router (it routes the whole household through the relay).
*Reopen if.* Namecheap's dynamic DNS adds IPv6, or Hoppy-style relays disappear.

### §16. homecloud builds one generic NixOS image; each home's values are written onto it at flash time

*Why.* One CI artifact for every customer, and per-home secrets (name, sign-up token, DDNS password) never pass through CI.
*Rejected.* An image built per order (a CI build per customer, their secrets in CI).
*Reopen if.* Flash-time writes can't reach something the image needs at first boot.

### §17. Platform serves every update we build; devices pull, in stages

*Why.* It's how most device makers ship updates, and it keeps us out of firmware we don't build.
*Rejected.* The home server mirroring the phone's updates (an uncommon pattern, more to run). Updating NVIDIA's firmware (not ours to update).
*Reopen if.* Owners want to approve updates before they install.

### §18. Two model families, each a small local model with its big hosted sibling, picked by evals under a price cap

*Why.* Siblings share prompts, tool calls and quirks, so routing between local and hosted never changes how an agent behaves. Two families is as many quirks as people can keep in their heads, and the second slot is how a new maker gets in: its family replaces one by beating it in evals within the price per token.
*Rejected.* One family (tied to one company's roadmap). A local and a hosted model from different makers (they behave differently). More families (too many quirks).
*Reopen if.* One local model does every job well.

### §19. Each agent sees only its own skills

*Why.* An injected prompt reaches only that agent's tools. Janus, who answers strangers' calls, has none.
*Rejected.* One agent with every skill.
*Reopen if.* Handoffs between agents cost more than they protect.

### §20. Voice goes to Home Assistant first; OpenClaw only when no command matches

*Why.* Everyday commands answer locally in under a second, with no model.
*Rejected.* Every utterance to the agent (slower, costlier).
*Reopen if.* The decision model routes as fast.

### §21. Each home's domain is bought in the owner's name

*Why.* Principle 1: the home's address works without us.
*Rejected.* A subdomain of ours (we'd be load-bearing).
*Reopen if.* Buying in the owner's name can't be automated at order.

### §22. We sell one phone: Fairphone

*Why.* One maker that shares our values: repairable, supported for years, and it relocks with our keys. It's the one phone we boot-test every night.
*Rejected.* Selling several makers' phones (more to test, and most can't relock with our keys).
*Reopen if.* Fairphone stops relocking with custom keys, or leaves LineageOS.

### §23. The ROM follows LineageOS's device list: every device on its latest branch that KernelSU can root

*Why.* It reaches as many owners as possible, the way microG does. Root is the gate, because OpenClaw needs it. For that reach we accept untested builds and unlocked bootloaders: only the phone we sell is tested (§22).
*Rejected.* Fairphone only (too few owners). Every device, rooted or not (no product without root). Older Lineage branches (a product layer to keep up per branch).
*Reopen if.* One pass over every device takes longer than two months on our build host.

### §24. A home builds its own system: our release plus its own part, where plugins (Nix flakes) and Vulcan's changes live

*Why.* "Add Jellyfin to my home" has to last through every update, for any app, without us. One config system (§13): Nix declares a plugin's containers, its skills for one agent and its phone apps the same way it declares homecloud's own, so all of it switches and rolls back together. If the home's own part breaks a release, the home runs our release alone and tells the owner. Asking in the chat is the yes, because the agents have full access anyway (§8). OTIUM lists no plugins: the owner decides what runs. Plugin updates wait for the owner's OK, because no staged rollout tests a third-party repo.
*Rejected.* Finished systems only (a home gets no app we didn't add for everyone). Umbrel-style compose stores (docker-compose next to Nix: a second config system). Agent skills only (the owner would run the services by hand). A press of the server's power button as the yes (Vulcan has root, so it only annoys).
*Reopen if.* Building at home takes too long on the smallest server we sell, or plugin authors won't write the few lines of Nix.

### §25. Apps run as containers; Caddy and the databases run as systemd services; Nix declares both

*Why.* Containers are isolated and easy to debug (`docker logs`, `docker exec`), and nearly every self-hosted app ships an image. Caddy, Postgres and Redis are plumbing the apps share, and NixOS's own modules run them as systemd services: one Postgres and one Redis to upgrade and back up, not one per app. Nix declares all of it, so it switches and rolls back with the rest of the system (§13); the data itself doesn't roll back.
*Rejected.* Apps as native NixOS modules (harder for us to debug). A database container per app (each one upgraded and backed up on its own). Docker Compose next to Nix (two config systems).
*Reopen if.* An app we need ships no container image, or can't use the shared Postgres or Redis.

### §26. Delivery is static files on S3 and CloudFront, declared in OpenTofu; builds stay on our build host

*Why.* Everything we deliver is a file: the F-Droid repo, update files, ROMs and the binary cache. With no server, it's idle and nearly free until someone downloads, and the build host can be wiped or rebuilt without taking delivery offline. Each device keeps a fixed bucket, and the published files decide which buckets see a release, so staging needs no server and phones keep the stock updater. The signing keys never leave the build host.
*Rejected.* A server we run, at home or on a VPS (always on, one more box to keep up). Builds in the cloud (our build host's cores and KVM cost nothing). CloudFormation (AWS-only; OpenTofu can move to another provider).
*Reopen if.* Download bandwidth costs more than a server with bandwidth included.

### §27. Routers run upstream OpenWrt that homecloud builds with Image Builder; we sell only models upstream supports

*Why.* Principle 3: vendor firmware would make a closed part load-bearing. Image Builder assembles upstream's own packages with our settings, with no compiling and no fork, and it can only target models upstream supports, so a model without upstream support can't slip in. One router per color at the same spec (tri-band Wi-Fi 7), so picking a color never costs features. White is the ASUS ZenWiFi BT8 (upstream since 25.12). Black is the GL.iNet Flint 3, which ships once upstream supports its chip (IPQ5332, openwrt/openwrt#23161): we help land that upstream rather than carry a fork. We accept its known Qualcomm Wi-Fi firmware hang (after hours of heavy load the radios drop for seconds, then recover) until Qualcomm fixes it. Both models were FCC-authorized before routers made abroad went on the FCC Covered List (2026-03-23), so both can still be sold in the US. The home server flashes a new image when a release changes it.
*Rejected.* GL.iNet Flint 2 (black, but Wi-Fi 6). GL.iNet Flint 4 (matches the BT8, but has no FCC authorization). TP-Link BE450 and ASUS RT-BE59 (no 6 GHz band). A black cover over a white BT8. Vendor firmware with our settings applied on top (closed and load-bearing). Building OpenWrt from source (then we own a fork).
*Reopen if.* The Flint 3's chip stalls upstream or its Wi-Fi hang gets worse; GL.iNet wins a Conditional Approval for the Flint 4; counsel finds we can't sell a router we flashed; or a router needs a package upstream doesn't carry.

### §28. A device's open-source share is the installed bytes of its shipped image under an open license; closed firmware counts as closed

*Why.* Bytes are the one measure that also covers closed firmware, which has no source to count. Each device gets its own number from its own build: router, home server, phone and laptop. The Home AI box is reported on its own (CUDA alone is gigabytes). Installed (uncompressed) bytes, because a compressed image can't be split by component. Licenses come from each build's own metadata (NixOS `meta.license`, OpenWrt `PKG_LICENSE`, the ROM's vendor-file list), and one table judges them all: nixpkgs' `lib.licenses`, by SPDX ID, at the revision our build host pins. Deprecated SPDX IDs are first rewritten to the replacements SPDX publishes (`<obsoletedBy>` in one pinned `spdx/license-list-XML` release that every build reads), repeated until none is left; a `WITH` expression is open only if both its license and its exception are free; vague kinds like a bare "BSD" are not guessed. A component is open only if every license it lists is free there. No license, or an ID the table doesn't know, counts as closed. The number is an estimate: we publish it with the work behind it (component list, bytes, license, and how much was unknown). The site shows no number until a build has produced one.
*Rejected.* Counting packages (one closed firmware package counts the same as a whole library). Counting lines of source (closed parts have none, so the share comes out inflated).
*Reopen if.* A build can't attribute its bytes to a license.

### §29. One password for the whole home, and one vault that opens with it

*Why.* People hate passwords. The home makes one for all its apps, the phone signs itself in and shows it behind the fingerprint, so nobody has to choose or remember it. The same password opens the vault (Vaultwarden) with every website's login. The owner, on the phone and the laptop, and Mercury, in the home's browser, sign in with the same saved logins, and nobody has to share or copy one. The home knows the password, so its agents can open the vault too, which fits §8.
*Rejected.* The browsers' own password stores (Chromium syncs only through a Google account, and the home's browser would need a copy). A KeePass file (needs a file sync, and two edits at once clash). A second account for Mercury with shared logins (every login has to be shared by hand). A master password of its own (one more to remember). Apps' keys for talking to each other in the vault (nothing would start without it). Single sign-on (not every app supports it; later).
*Reopen if.* Every app in the home supports single sign-on, or sharing a home means sharing logins with only some of its people.

### §30. We build on projects whose income doesn't depend on the people using them, and help the ones that fall behind

*Why.* A project that earns from ads, crypto or data puts that into the product, and we'd be switching it off in every release until they stop letting us. A project that's only short of hands can be helped, and everyone who uses it gains. A company behind a project is fine if it sells support, hosting or hardware. Example: the browser. Brave earns from ads and crypto; Kromite is Chromium without that, kept up to date by two people in their spare time, so the phone runs it and we help them, for example with defaults a normal person can live with. The laptop is the exception and runs Chromium: Mercury works there through an extension, which Kromite blocks on purpose. When two choices are equal, the one that's the same on phone and laptop wins.
*Rejected.* The most polished app, whoever pays for it (Brave with everything switched off). Our own fork of whatever falls behind (§9). Waiting until somebody else fixes it.
*Reopen if.* Helping one project costs us more than the app is worth to the owner, or it doesn't want the help.
