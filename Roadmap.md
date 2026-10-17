# Roadmap / Feuille de route

> Suggest features / proposer des fonctionnalités : [open an issue](https://github.com/aixisstudio/Snitch/issues/new?template=feature_request.md)

## v1.x — in progress / en cours

- [ ] **Signed & notarized macOS build** / build macOS signée et notarisée (needs an Apple Developer account — contributions welcome)
- [ ] **Windows installer** / installateur Windows (Npcap bundle, MSI or NSIS)
- [ ] **Linux packages** / paquets Linux (.deb/.rpm/AppImage alongside Docker)
- [ ] Deeper tracker coverage — community-editable lists are already in `backend/classifier/lists/`
- [ ] Export formats — per-host/session CSV & PCAP slices / exports CSV et PCAP par hôte

## Ideas being evaluated / pistes à l'étude

- Bandwidth per-process historical view / historique de débit par processus
- Custom alert rules UI / règles d'alerte personnalisées dans l'UI
- Light theme / thème clair
- More languages — the i18n layer is ready / l'i18n est prête pour d'autres langues
- Optional remote pairing for headless hosts (consent-gated, token-protected) / appairage d'hôtes sans écran

## Done / Fait

- [x] Real-time force graph + world map / graphe de force + carte du monde temps réel
- [x] Offline geolocation (bundled DB-IP Lite) / géolocalisation hors ligne
- [x] Per-process attribution / attribution par processus
- [x] Anomaly detection + persisted suppressions / détection d'anomalies + suppressions persistées
- [x] Passive LAN discovery / découverte LAN passive
- [x] Privacy score / score de confidentialité
- [x] Full EN/FR UI / interface complète EN/FR
- [x] macOS app release (unsigned) / release macOS (non signée)
- [x] Docker deployment (Linux) / déploiement Docker (Linux)
- [x] **Windows support (v1.0.5)** — app boots + captures with Npcap / l'app démarre et capture sous Windows
- [x] Per-process icons in the Apps table / icônes par processus dans le tableau

*Contributions welcome — see [CONTRIBUTING.md](https://github.com/aixisstudio/Snitch/blob/main/CONTRIBUTING.md) and the `good first issue` label.*
