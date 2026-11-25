# Installation (FR)

> 🇬🇧 English version: [[Installation]]

## macOS (Apple Silicon) — recommandé

1. Téléchargez **Wiretap-macos-arm64.zip / .dmg** depuis la [page des releases](https://github.com/aixisstudio/Wiretap/releases) — ou `brew install --cask aixisstudio/tap/wiretap` (retire la quarantaine automatiquement).
2. Décompressez et glissez `Wiretap.app` dans `/Applications`.
3. **La build n'est pas signée** (pas de certificat Apple Developer). macOS la bloque à la première ouverture :
   - Clic droit sur l'app → **Ouvrir** → confirmer **Ouvrir**, **ou**
   - Réglages Système → Confidentialité et sécurité → **Ouvrir quand même**.
4. La capture réelle exige des privilèges élevés — l'app demande votre mot de passe (sudo) une fois au démarrage de la capture. C'est inhérent à libpcap/BPF, comme Wireshark ou Little Snitch.

> Envie de jeter un œil sans rien installer ? Le **mode démo** (`WIRETAP_DEMO=1`) simule du trafic synthétique — aucun privilège requis. Voir le [[Guide d'utilisation|Guide-utilisation-FR]].

## Linux — paquets ou Docker

**Paquets natifs** (depuis la [dernière release](https://github.com/aixisstudio/Wiretap/releases/latest)) : `Wiretap-x86_64.AppImage` (GUI portable), `wiretap-linux-amd64.deb` et `wiretap-linux-amd64.snap`. Le pipeline construit aussi un `.rpm` à chaque tag. Les serveurs headless peuvent utiliser la formule Homebrew : `brew install aixisstudio/tap/wiretap` → binaire daemon `wiretapd`.

**Docker** — la capture fonctionne via `network_mode: host`, le conteneur voit le vrai trafic de l'hôte.

```bash
git clone https://github.com/aixisstudio/Wiretap.git wiretap
cd wiretap
sudo docker compose up --build
```

Récupérez ensuite le jeton API (affiché une fois dans les logs du backend, ou `cat data/api_token.txt`) et ouvrez **http://localhost:8000/?token=JETON** dans votre navigateur.

En arrière-plan : `sudo docker compose up -d --build`

**Limites Docker**
- L'attribution par processus est limitée aux processus du conteneur (les PID hôtes ne sont pas partagés par défaut).
- Le scanner LAN peut être indisponible selon la configuration réseau.
- ⚠️ Docker Desktop sur macOS/Windows tourne dans une VM et **ne peut pas** capturer le trafic de l'hôte — utilisez l'app native sur ces plateformes.

## Windows — supporté depuis la v1.0.5

**winget :** une soumission pour la v1.0.8 est [en validation chez Microsoft](https://github.com/microsoft/winget-pkgs/pull/455520) ; le pipeline de release soumettra automatiquement le dernier build NSIS à chaque tag — une fois fusionné : `winget install aiXisStudio.Wiretap`.

**Installeurs en un clic (à partir de la v1.0.6) :** la CI construit deux `.exe` à chaque tag — **Wiretap Setup** (Electron NSIS : fenêtre native, tray, détection Npcap intégrée, prompt UAC au lancement) et **Wiretap-Lite-Setup** (Inno Setup : backend seul, l'UI s'ouvre dans le navigateur). Les deux installent dans Program Files et exigent [Npcap](https://npcap.com/) pour la capture — l'installeur le détecte et renvoie vers la page officielle (Npcap n'est jamais embarqué : sa licence gratuite interdit la redistribution).

**Backend précompilé (manuel) :** téléchargez `wiretap-backend-windows-latest.tar.gz` depuis la [dernière release](https://github.com/aixisstudio/Wiretap/releases/latest), extrayez-le, installez [Npcap](https://npcap.com/), puis lancez `wiretap-backend.exe` **en Administrateur** — il affiche le jeton API une fois. Ouvrez `http://127.0.0.1:8000/?token=JETON` dans votre navigateur, ou associez-le à l'app Electron.

L'app packagée démarre et capture désormais correctement sous Windows : crash au démarrage `console=False` corrigé, et la capture choisit l'interface qui porte la route par défaut (fini le `vEthernet (WSL)` qui affichait 0 hôte externe).

**Compiler depuis les sources** — Prérequis : Python 3.11+, Node.js 18+, [Npcap](https://npcap.com/) installé, et un terminal **Administrateur** (la capture de paquets bruts l'exige).

```powershell
# Backend — API sur http://127.0.0.1:8000
cd backend
pip install -r requirements.txt
python run_backend.py   # affiche le jeton API une fois

# Frontend (autre terminal) — UI sur http://localhost:5173/?token=JETON
cd frontend
npm install
npm run dev

# Electron (optionnel, terminal admin) — jeton injecté automatiquement
cd electron
npm install
set VITE_DEV=1
npx electron .
```

## Compiler l'installateur macOS vous-même

```bash
# 1 — Compiler le backend (PyInstaller)
cd backend
pip install pyinstaller
pyinstaller backend.spec --distpath ../dist/backend

# 2 — Construire le frontend
cd frontend
npm run build

# 3 — Construire l'app Electron
cd electron
npm run build:dir
```

Résultat : `dist/installer/mac-arm64/Wiretap.app`.

## Serveur headless / agent de flotte

Wiretap tourne aussi sans GUI — unité `systemd` durcie, `.deb`/`.rpm` via nfpm, image Docker, chart Helm (`deploy/helm/wiretap`), et un **agent Rust zéro-dépendance** (`agent/`) qui envoie les événements sockets à un collecteur central. Enrôlement, jetons et contrat `wiretap-agent/1` : voir [[Flotte & agent|Fleet-and-Agent]]. Configuration déclarative : un `wiretap.toml` — provisionnement à l'échelle via Ansible (`deploy/ansible/`), Puppet, Salt ou GPO.

## Où vivent vos données

| Chemin | Contenu |
|---|---|
| `~/Library/Application Support/Wiretap/` (macOS) ou `data/` | Base SQLite (`wiretap.db`), logs, `api_token.txt`, bases GeoIP extraites |

Tout reste sur votre machine — voir [[Sécurité & confidentialité|Security-and-Privacy]].
