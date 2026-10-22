# Roadmap / Feuille de route

> Canonical file / fichier canonique : [ROADMAP.md](https://github.com/aixisstudio/Snitch/blob/main/ROADMAP.md)
>
> Suggest or vote on features / proposez ou votez : [Discussions → Ideas](https://github.com/aixisstudio/Snitch/discussions/categories/ideas) · concrete bugs / bugs : [Issues](https://github.com/aixisstudio/Snitch/issues)

## ✅ Shipped / Livré

- **v1.0.4** — first public release: real-time graph + world map, per-process attribution, offline geolocation (.mmdb), anomaly alerts, privacy score, passive LAN discovery (ARP/OUI), mic/camera monitoring (Windows/Linux), demo mode, EN/FR UI. / première release publique : graphe + carte temps réel, attribution par processus, géoloc hors-ligne, alertes, score de confidentialité, découverte LAN passive, monitoring micro/caméra, mode démo, UI EN/FR.
- **v1.0.5** — **Windows support** (Npcap, packaged backend, community-driven), process icons, +24 tracker domains, `console=False` crash fix, interface auto-selection, dependency upgrades. / **support Windows**, icônes de processus, +24 domaines trackers, correctifs.
- Also live / également : Docker image on GHCR, Homebrew tap (`brew install --cask aixisstudio/tap/snitch`), winget package [submitted](https://github.com/microsoft/winget-pkgs/pull/455520), zh-CN README, GitHub Discussions.

## 🚧 v1.x — in progress / en cours

- [ ] **Signed & notarized macOS build** — needs an Apple Developer account ($99/yr); the tap strips quarantine meanwhile / build macOS signée et notarisée — le tap retire la quarantaine en attendant
- [ ] **Homebrew upstream** (`brew install --cask snitch`) — blocked: `snitch` formula name already taken by an unrelated project; revisit after Developer ID signing / bloqué : nom `snitch` déjà pris ; à revoir après la signature
- [ ] **winget** — [PR #455520](https://github.com/microsoft/winget-pkgs/pull/455520) awaiting Microsoft review / en attente de Microsoft
- [ ] **Linux packages** — .deb / .rpm / AppImage alongside Docker / paquets Linux en plus de Docker
- [ ] **Export formats** — per-host/session CSV & PCAP slices / exports CSV et PCAP par hôte ou session
- [ ] **Deeper tracker coverage** — community-editable lists in `backend/classifier/lists/` / couverture trackers — listes éditables par la communauté

## 💭 Under consideration / à l'étude

- Per-process bandwidth history / historique de débit par processus
- Custom alert rules in the UI / règles d'alerte personnalisées dans l'UI
- ~~Light theme / thème clair~~ — shipped in v1.0.8 / livré en v1.0.8
- More languages — i18n layer is ready / autres langues — l'i18n est prête
- Optional remote pairing for headless hosts — consent-gated, token-protected / appairage optionnel d'hôtes sans écran
- Map layers: ASN / organisation view / couches de carte : vue ASN / organisation

## 🚫 Out of scope / hors périmètre

By design / par conception :

- **Blocking / firewall rules** — Snitch observes and explains, it does not block. Use [OpenSnitch](https://github.com/evilsocket/opensnitch) or [Portmaster](https://safing.io/) for blocking. / **Blocage** — Snitch observe, il ne bloque pas.
- **Telemetry, accounts, cloud sync** — never. / **Télémétrie, comptes, cloud** — jamais.
- **Network-wide IDS** — Snitch watches *this* machine. / **IDS réseau global** — Snitch observe *cette* machine.

## 🤝 Contribute / contribuer

`good first issue` labels · tracker-list PRs (`backend/classifier/lists/`) · translations · Linux packaging. See [CONTRIBUTING.md](https://github.com/aixisstudio/Snitch/blob/main/CONTRIBUTING.md).
