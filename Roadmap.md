# Roadmap / Feuille de route

> Canonical file / fichier canonique : [ROADMAP.md](https://github.com/aixisstudio/Wiretap/blob/main/ROADMAP.md)
>
> Suggest or vote on features / proposez ou votez : [Discussions → Ideas](https://github.com/aixisstudio/Wiretap/discussions/categories/ideas) · concrete bugs / bugs : [Issues](https://github.com/aixisstudio/Wiretap/issues)

## ✅ Shipped / Livré

- **v1.0.x** — real-time graph + world map, per-process attribution, offline geolocation (.mmdb), anomaly alerts, privacy score, passive LAN discovery, mic/camera monitoring, demo mode, **Windows support** (Npcap), 8-language UI, one-click installers (macOS zip/dmg, NSIS + Inno `.exe`, AppImage/.deb/.snap), auto-update / graphe + carte temps réel, géoloc hors-ligne, alertes, support Windows, 8 langues, installateurs en un clic, auto-update.
- **v1.2** — **outbound firewall**: OS-native rules (IP/CIDR/domain/process/port via `netsh`/`iptables`/`pf`), lockdown panic switch, kill/suspend, opt-in TI + webhooks, DNS-tunnel/cleartext/country-baseline detection, security audit, forensics export / **pare-feu sortant** : règles natives OS, lockdown, détections, audit, export forensique.
- **v1.3–v1.4** — research features: eBPF `tcpconnect` probe + cgroup enforcement, Windows WFP ctypes engine, macOS NetworkExtension skeleton, Frida deep-inspect + byte-head observation, Merkle module integrity, PMU counters (Linux), sinkhole + zero-egress sandbox, `tc` egress throttling, `.pcap` export, loopback-only local SLM / recherche : sonde eBPF, WFP, NetworkExtension, Frida, intégrité Merkle, compteurs PMU, sinkhole, sandbox, throttling, export `.pcap`, SLM local.
- **v1.5.x** — **enterprise/SOC layer**: `wiretap.toml` declarative config, CEF + RFC 3164 syslog + `format=ecs` NDJSON, Sigma import + YARA-L export, `/remote/fleet` view + Helm chart, Ansible/Puppet/Salt/GPO deploys, hardened systemd + nfpm `.deb`/`.rpm`, free TI feeds, MkDocs + `INTEGRATIONS.md` ×7 languages / **couche entreprise** : config déclarative, SIEM, Sigma/YARA-L, vue de flotte, déploiements, packaging nfpm, flux TI, docs.
- **v1.6.x** — **agent & fleet identity**: zero-dep Rust agent (Linux `/proc` socket→PID), per-agent enrollment (`sagt_…` hashed tokens, `/ingest/revoke`), automatic `ti_feeds` refresh worker, cross-OS agent CI, headless `wiretapd` Homebrew formula, all CodeQL alerts closed, 235-test backend / **agent & identité** : agent Rust, jetons dédiés hashés, refresh TI auto, CI 3 OS, formule `wiretapd`, CodeQL propre, 235 tests.

Also live / également : Docker image on GHCR, Homebrew tap (cask `wiretap` + formula `wiretapd`), GitHub Discussions.

## 🚧 In progress / en cours

- [ ] **Signed Windows installer** — CI wired for [SignPath](https://signpath.org) OSS; activates once the application is accepted (`docs/SIGNING.md`) / CI branchée sur SignPath OSS ; s'active à l'acceptation
- [ ] **Signed & notarized macOS build** — needs a paid Apple Developer account; the tap strips quarantine meanwhile / compte Apple Developer payant exigé ; le tap retire la quarantaine
- [ ] **winget** — PR v1.0.8 under review; pipeline auto-submits new builds once installer assets exist / PR en revue ; le pipeline soumettra les builds suivants
- [ ] **Chocolatey** — package ready; awaits a maintainer `CHOCO_API_KEY` / paquet prêt ; attend la clé `CHOCO_API_KEY`
- [ ] **Agent attribution on Windows/macOS** — `GetExtendedTcpTable` / `libproc` backends / backends d'attribution Windows/macOS
- [ ] **Fleet scale-out** — queue-backed collector + PostgreSQL/TimescaleDB for >1 000 agents / collecteur à file + TimescaleDB au-delà de 1 000 agents

## 🚫 Out of scope / hors périmètre

By design / par conception :

- **Telemetry, accounts, cloud sync** — never. / **Télémétrie, comptes, cloud** — jamais.
- **Passive network-wide IDS** — Wiretap watches the machines it runs on, not the whole network. / **IDS passif global** — Wiretap observe les machines où il tourne, pas tout le réseau.
- **User-space packet filtering** — blocking is delegated to the OS-native firewall (or future kernel components), never reimplemented in Wiretap itself. / **Filtrage user-space** — le blocage passe par le pare-feu natif de l'OS, jamais réimplémenté.

## 🤝 Contribute / contribuer

`good first issue` labels · tracker-list PRs · translations · agent backends (Windows `GetExtendedTcpTable`, macOS `libproc`). See [CONTRIBUTING.md](https://github.com/aixisstudio/Wiretap/blob/main/CONTRIBUTING.md).
