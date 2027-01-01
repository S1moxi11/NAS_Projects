<div align="center">

<img src="assets/hero.svg" alt="NAS Projects : un NAS, une vingtaine de conteneurs Docker et des applications faites maison" width="100%">

<br><br>

**Mon homelab, de l'architecture réseau aux applications que j'ai conçues pour lui.**

![Docker](https://img.shields.io/badge/Docker%20Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white)
![WireGuard](https://img.shields.io/badge/WireGuard-88171A?style=for-the-badge&logo=wireguard&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)

[Vue d'ensemble](#vue-densemble) · [Catalogue](#catalogue-des-projets) · [Dashboard](#dashboard) · [BookStack](#bookstack) · [Défis résolus](#défis-techniques-résolus) · [Feuille de route](#feuille-de-route)

</div>

> [!NOTE]
> **Toutes les données sont anonymisées.** Les adresses (`192.168.1.X`), domaines (`mon-domaine.tld`), comptes (`utilisateur_admin`) et secrets (`[MOT_DE_PASSE_MASQUÉ]`) sont des exemples. Les interfaces montrées sont des mockups redessinés en SVG, avec des données fictives.

---

## Vue d'ensemble

Un seul NAS, allumé en permanence, héberge mes médias, ma documentation, mes outils de supervision et mes propres applications. Chaque service tourne dans son conteneur et se décrit dans un fichier Compose.

<img src="assets/architecture.svg" alt="Schéma d'architecture : les proches passent par Cloudflare, l'administrateur par WireGuard, les appareils locaux par AdGuard et Nginx Proxy Manager" width="100%">

### Le socle

| Élément | Choix | Pourquoi |
| :--- | :--- | :--- |
| **Matériel** | NAS UGREEN, processeur Intel, environ 8 Go de mémoire | Basse consommation, conversion vidéo matérielle (QuickSync) |
| **Système** | UGOS Pro, basé sur Debian | Accès SSH et outils Linux habituels |
| **Conteneurs** | Docker Compose, géré dans l'application Docker d'UGOS | Un dossier par projet, facile à sauvegarder et à recréer |
| **Volume 1** | Configurations et bases de données | Petit, précieux, sauvegardé chaque nuit |
| **Volume 2** | Médias et téléchargements | Volumineux et remplaçable, donc non sauvegardé |
| **Droits** | Un même couple `PUID` / `PGID` pour les conteneurs qui partagent des fichiers | Aucun conflit de permissions entre services |

### Trois façons d'entrer

| | Cloudflare Tunnel | WireGuard | Réseau local |
| :--- | :--- | :--- | :--- |
| **Pour qui** | Les proches | L'administrateur, en déplacement | Les appareils de la maison |
| **Donne accès à** | Jellyfin et Ntfy seulement | Tous les services | Tous les services |
| **Chiffrement** | HTTPS, certificat automatique | Tunnel VPN | HTTP, réseau privé |
| **Port web ouvert sur la box** | Aucun | Aucun | Aucun |

> [!IMPORTANT]
> Une règle guide tout le reste : **aucune interface d'administration n'est exposée sur Internet.**

---

## Catalogue des projets

| | Projet | Rôle | Stack | Origine |
| :---: | :--- | :--- | :--- | :---: |
| 📊 | [**Dashboard**](#dashboard) | Tour de contrôle du NAS | Go, JavaScript, API Docker | **Maison** |
| 📚 | [**BookStack**](#bookstack) | Documentation de chaque service | Laravel, MariaDB, thème sur mesure | Personnalisé |
| 🎬 | [**Chaîne multimédia**](#chaîne-multimédia) | Demander, ranger et regarder | Jellyfin, Seerr, suite Arr | Intégration |
| 🌐 | [**Réseau et accès**](#réseau-et-accès) | Entrer sans exposer | Cloudflare, WireGuard, AdGuard, NPM | Intégration |
| ⚡ | [**Réveil du PC**](#réveil-du-pc-à-distance) | Allumer un PC depuis n'importe où | Python, systemd, Wake-on-LAN | **Maison** |
| 🛟 | [**Backrest et Ntfy**](#sauvegardes-et-alertes) | Sauvegarder et prévenir | Restic, stockage objet, push | Intégration |
| 🏠 | [**Maquette 3D**](#maquette-3d) | Visiter un logement dans le navigateur | React, Three.js, Blender | **Maison** |
| 📈 | [**Bot de trading**](#bot-de-trading-simulation) | Tester une stratégie, argent fictif | Python, SQLite | **Maison** |
| 💶 | [**Ghostfolio**](#ghostfolio) | Suivre son patrimoine en privé | PostgreSQL, Redis | Intégration |

---

## Dashboard

![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black) ![Alpine](https://img.shields.io/badge/Alpine-0D597F?logo=alpinelinux&logoColor=white) ![PWA](https://img.shields.io/badge/Web%20app-iPhone-5A0FC8?logo=pwa&logoColor=white)

**Objectif :** voir l'état complet du NAS en un coup d'œil, sur ordinateur comme sur iPhone, sans que l'outil de supervision pèse lui-même sur la machine.

<img src="assets/dashboard.svg" alt="Mockup de la page d'accueil du dashboard : météo, ressources, services, conteneurs, derniers ajouts Jellyfin et raccourcis" width="100%">

**Cinq pages que l'on fait glisser** au doigt, au trackpad ou avec les flèches du clavier :

| Page | Contenu |
| :--- | :--- |
| **Accueil** | Météo, ressources, services, conteneurs les plus gourmands, Jellyfin, raccourcis |
| **Services** | Une carte par service : état, latence, CPU et RAM de son conteneur |
| **Activité** | Courbes en direct et liste triable de tous les conteneurs |
| **Système** | Processeur, mémoire, débit réseau, disques et volumes |
| **Finance** | État du bot de trading et cours suivis |

<img src="assets/dashboard-mobile.svg" alt="Mockup mobile : pages Services, Activité et Système" width="100%">

### Comment il reste léger

```mermaid
flowchart LR
    V["Page affichée"] -->|"demande ses données"| G["Serveur Go"]
    G -->|"lecture"| D["API Docker"]
    G -->|"lecture"| P["/proc de l'hôte"]
    G -->|"HTTP"| S["Services et Jellyfin"]
    X["Page masquée"] -.->|"aucune requête"| G
```

- **Rien ne tourne en arrière-plan.** Le serveur ne mesure que lorsqu'une page le demande. Un onglet masqué arrête tout.
- **Chaque page a son rythme.** De 2 secondes pour le système à 15 minutes pour la météo.
- **Un seul binaire.** L'interface est embarquée dans l'exécutable Go, dont la seule dépendance externe lit le YAML.
- **Des limites strictes.** Le conteneur est plafonné à 96 Mo et un demi-cœur. J'ai relevé environ 10 Mo utilisés.

<details>
<summary><b>Voir le fichier Compose (anonymisé)</b></summary>

```yaml
services:
  dashboard:
    build: ./app
    container_name: nas-dashboard
    ports:
      - "${DASHBOARD_PORT}:8080"
    volumes:
      - ./config:/app/config:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro  # état des conteneurs
      - /proc:/host/proc:ro                           # débit réseau réel
    mem_limit: 96m
    cpus: 0.5
    restart: unless-stopped
```

Le socket Docker donne un accès étendu à la machine, même monté avec `:ro`. Le code n'envoie que des requêtes de lecture, et le dashboard reste limité au réseau local et au VPN.

</details>

**Défis résolus**

- **Bordure noire sur iPhone :** en plein écran, iOS annonce une hauteur trop petite à la web app. Le dashboard recalcule la vraie hauteur de l'écran.
- **Débit réseau faux :** un conteneur ne voit que son propre réseau. Lire le `/proc` de l'hôte donne les vrais chiffres.
- **Accueil vide :** quand personne ne regarde Jellyfin, la carte affiche les derniers ajouts.

---

## BookStack

![BookStack](https://img.shields.io/badge/BookStack-0288D1?logo=bookstack&logoColor=white) ![Laravel](https://img.shields.io/badge/Laravel-FF2D20?logo=laravel&logoColor=white) ![MariaDB](https://img.shields.io/badge/MariaDB-003545?logo=mariadb&logoColor=white) ![Markdown](https://img.shields.io/badge/Markdown-000000?logo=markdown&logoColor=white)

**Objectif :** garder la mémoire de chaque installation, panne et solution, pour pouvoir tout reconstruire sans repartir de zéro.

<img src="assets/bookstack.svg" alt="Mockup d'une page du wiki BookStack : bandeau coloré, chiffres clés, schéma, cartes de services et encadré" width="100%">

**Fonctionnalités clés**

- **18 pages en 4 livres :** architecture, automatisation, multimédia, administration.
- **Même plan pour chaque service :** rôle, schéma, installation, dépannage.
- **Une couleur par domaine**, pour se repérer sans lire.
- **Pannes repliables**, avec le symptôme, la cause et la solution.

### Un thème sur mesure, publié par script

BookStack range ses pages dans une base de données, pas dans des fichiers. J'utilise donc un thème officiel complété par une commande d'administration, qui publie les pages écrites en Markdown :

```mermaid
flowchart LR
    M["Pages Markdown"] --> C{"Page modifiée<br>à la main ?"}
    C -->|"non"| U["Mise à jour"]
    C -->|"oui"| I["Ignorée et signalée"]
    U --> R["Révision conservée"]
    R --> B[("MariaDB")]
```

Le script de déploiement sauvegarde la base avant de commencer, et remet l'ancienne configuration si le wiki ne redémarre pas.

**Défis résolus**

| Problème | Cause | Solution |
| :--- | :--- | :--- |
| Connexion à la base refusée | MariaDB ne lit le mot de passe qu'à sa première création | Recréer la base, sur une installation vierge uniquement |
| Ancien identifiant toujours utilisé | Un `.env` généré au premier démarrage n'est plus jamais réécrit | Corriger ce fichier, puis recréer le conteneur |
| Wiki affiché sans styles | `APP_URL` différente de l'adresse visitée | Aligner les deux exactement |

---

## Chaîne multimédia

![Jellyfin](https://img.shields.io/badge/Jellyfin-00A4DC?logo=jellyfin&logoColor=white) ![Sonarr](https://img.shields.io/badge/Sonarr-2596BE?logo=sonarr&logoColor=white) ![Radarr](https://img.shields.io/badge/Radarr-FFCB3D?logo=radarr&logoColor=black) ![qBittorrent](https://img.shields.io/badge/qBittorrent-2F67BA?logo=qbittorrent&logoColor=white)

**Objectif :** une seule adresse pour demander et regarder, le reste se fait tout seul.

```mermaid
flowchart LR
    U["Utilisateur"] -->|"demande"| S["Seerr"]
    S --> A["Sonarr et Radarr"]
    A <-->|"recherche"| P["Prowlarr"]
    A --> Q["qBittorrent"]
    Q -->|"hardlink"| J["Jellyfin"]
    J -->|"lecture"| U
    J -.->|"nouveau titre"| N["Ntfy"]
```

| Service | Rôle |
| :--- | :--- |
| **Jellyfin** | Bibliothèque et lecture sur TV, tablette, téléphone et navigateur |
| **Seerr** | Guichet des demandes, intégré directement dans Jellyfin |
| **Sonarr et Radarr** | Choix de la version, renommage et rangement |
| **Prowlarr** | Gestion centralisée des sources |
| **qBittorrent** | Téléchargement, avec une catégorie par application |

**Défis résolus**

- **Un fichier, deux emplacements, aucune copie.** Les liens physiques (*hardlinks*) font apparaître le même fichier dans les téléchargements et dans la bibliothèque. Un fichier de 10 Go n'occupe que 10 Go, à condition que les deux dossiers soient sur le même volume.
- **Image saccadée sur une TV modeste.** La TV décode mal le HEVC 10 bits. Le NAS convertit le flux en H.264 avec QuickSync, sans saturer le processeur.
- **Moins de surface exposée.** Seerr avait sa propre adresse publique. Son intégration dans Jellyfin a permis de la supprimer.

> [!TIP]
> J'ai aussi développé [**JellyPulse**](https://github.com/S1moxi11/JellyPulse), une extension Jellyfin qui suggère des films à partir de ceux que l'on a aimés.

---

## Réseau et accès

![Cloudflare](https://img.shields.io/badge/Cloudflare%20Tunnel-F38020?logo=cloudflare&logoColor=white) ![WireGuard](https://img.shields.io/badge/WireGuard-88171A?logo=wireguard&logoColor=white) ![AdGuard](https://img.shields.io/badge/AdGuard%20Home-68BC71?logo=adguard&logoColor=white) ![NPM](https://img.shields.io/badge/Nginx%20Proxy%20Manager-F15833?logo=nginxproxymanager&logoColor=white)

**Objectif :** des adresses simples à la maison et un accès sûr ailleurs.

```mermaid
sequenceDiagram
    participant N as Navigateur
    participant A as AdGuard Home
    participant P as Nginx Proxy Manager
    participant D as Dashboard
    N->>A: Où est dashboard.lan ?
    A-->>N: 192.168.1.X
    N->>P: Ouvre dashboard.lan
    P->>D: Transmet au bon port
    D-->>N: Affiche la page
```

- **Cloudflare Tunnel :** le NAS ouvre lui-même une connexion sortante. L'adresse de la maison n'est pas publiée et le certificat HTTPS est automatique.
- **WireGuard :** un téléphone en 4G se comporte comme s'il était sur le Wi-Fi de la maison.
- **AdGuard Home :** filtre les publicités et fait pointer tous les noms en `.lan` vers le NAS.
- **Nginx Proxy Manager :** lit le nom demandé et l'envoie au bon service.

**Défis résolus**

- **DNS imposé par la box :** son réglage est verrouillé. Le DNS se configure donc sur chaque appareil, et une règle bloque le contournement par IPv6.
- **VPN actif mais NAS injoignable :** le proxy de Cloudflare ne transporte pas l'UDP de WireGuard. Le sous-domaine du VPN doit rester en « DNS seul ».

---

## Réveil du PC à distance

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![systemd](https://img.shields.io/badge/systemd-30D475?logo=systemd&logoColor=white)

**Objectif :** utiliser un PC puissant depuis une vieille machine de 2 Go de RAM, sans le laisser allumé en permanence.

```mermaid
sequenceDiagram
    participant C as Client léger
    participant N as Relais sur le NAS
    participant P as PC fixe
    C->>N: GET /wake (via WireGuard)
    N->>P: Paquet magique en broadcast
    P-->>P: Sort de veille
    C->>P: Bureau à distance
```

**Le défi :** un paquet Wake-on-LAN se diffuse sur le réseau local, en couche 2. WireGuard travaille en couche 3 et ne transporte pas cette diffusion. Le réveil direct par le VPN échoue donc toujours.

**La solution :** un petit serveur HTTP en Python, lancé par `systemd` sur le NAS, émet le paquet depuis l'intérieur du réseau. Un bouton du dashboard suffit à le déclencher.

<details>
<summary><b>Voir le cœur du relais (anonymisé)</b></summary>

```python
from http.server import BaseHTTPRequestHandler, HTTPServer
import subprocess

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/wake":
            subprocess.run(["wakeonlan", "-i", "192.168.X.255", "AA:BB:CC:DD:EE:FF"])
            self.send_response(200)
        else:
            self.send_response(404)
        self.end_headers()
```

</details>

---

## Sauvegardes et alertes

![Restic](https://img.shields.io/badge/Restic-Backrest-1F6FEB) ![Cloudflare R2](https://img.shields.io/badge/Cloudflare%20R2-F38020?logo=cloudflare&logoColor=white) ![ntfy](https://img.shields.io/badge/ntfy-317F6F?logo=ntfy&logoColor=white)

**Objectif :** survivre à une panne de disque, et savoir ce qui se passe sans ouvrir l'ordinateur.

```mermaid
flowchart LR
    V["Configurations<br>et documents"] -->|"chaque nuit"| B["Backrest"]
    B -->|"chiffré"| R["Stockage objet<br>hors site"]
    J["Jellyfin et Seerr"] -->|"événement"| N["Ntfy"]
    N -->|"notification"| T["Téléphone"]
```

| Backrest | Ntfy |
| :--- | :--- |
| Copies incrémentales et chiffrées | Un sujet par type d'alerte |
| 7 quotidiennes, 4 hebdomadaires, 2 mensuelles | Jeton obligatoire pour publier |
| Vérification du dépôt chaque mois | Fonctionne hors de la maison |

**Point fort :** la première version copiait sur une clé USB branchée au NAS. Le stockage hors site protège aussi contre le vol et l'incendie.

Pour comprendre une panne, **Dozzle** complète l'ensemble : il affiche en direct les journaux de tous les conteneurs, sans passer par SSH.

---

## Maquette 3D

![React](https://img.shields.io/badge/React%2019-20232A?logo=react&logoColor=61DAFB) ![Three.js](https://img.shields.io/badge/Three.js-000000?logo=threedotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Blender](https://img.shields.io/badge/Blender-E87D0D?logo=blender&logoColor=white)

**Objectif :** visiter un logement à l'échelle et essayer des travaux avant de les faire.

<img src="assets/maquette.svg" alt="Mockup du configurateur 3D : vue isométrique d'un logement inventé et panneau de réglages" width="100%">

- **Trois vues :** orbite, marche à hauteur d'yeux et visite réaliste.
- **Personnalisation :** scénarios, peintures, sols et meubles.
- **Lumière :** position du soleil selon la date et l'heure.
- **Surfaces :** sols, murs et plinthes calculés par pièce.

**Points forts**

- **Le NAS ne calcule rien.** Il envoie des fichiers statiques, et la 3D s'exécute sur l'appareil du visiteur.
- **Un plan invalide bloque la livraison.** Les tests vérifient les mesures pendant la construction de l'image.
- **Conteneur durci :** système de fichiers en lecture seule, aucun privilège, serveur web non root.

---

## Bot de trading (simulation)

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)

**Objectif :** mettre une stratégie automatique à l'épreuve des prix réels, avec de l'argent fictif.

```mermaid
flowchart LR
    K["Prix publics Kraken"] -->|"toutes les 4 h"| R["4 règles de tendance"]
    R --> G{"Risque<br>acceptable ?"}
    G -->|"oui"| P["Position simulée"]
    G -->|"non"| X["Aucune action"]
    P --> D["Tableau de bord"]
```

- **Dix cryptomonnaies** parmi les plus échangées, à la hausse comme à la baisse.
- **Risque encadré :** 0,5 % par position, levier total plafonné, arrêt d'urgence en cas de forte baisse.
- **Même code pour le test et le direct :** rejouée sur le passé, la boucle du bot fait les mêmes trades que le calcul.
- **49 tests** automatisés.

> [!WARNING]
> Le bot ne contient **aucun code pour passer de vrais ordres**. Les tests sur le passé montrent des baisses proches de 50 % en cours de route. C'est une expérience technique, pas un conseil en investissement.

---

## Ghostfolio

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-FF4438?logo=redis&logoColor=white)

**Objectif :** suivre son patrimoine sans confier ses chiffres à un service en ligne.

Trois conteneurs travaillent ensemble : l'application, sa base PostgreSQL et un cache Redis. Des contrôles de santé garantissent que la base est prête avant le démarrage de l'application, ce qui évite les échecs de migration. L'accès se limite au réseau local et au VPN.

---

## Défis techniques résolus

| Défi | Ce qui bloquait | Ce qui a débloqué |
| :--- | :--- | :--- |
| **Réveiller un PC par le VPN** | La diffusion ne traverse pas WireGuard | Un relais HTTP sur le NAS |
| **Superviser sans consommer** | Un outil actif en continu pèse sur la machine | Des mesures à la demande seulement |
| **Partager sans dupliquer** | Deux dossiers, donc deux fois l'espace | Des hardlinks sur un même volume |
| **Ouvrir aux proches sans s'exposer** | Ports à ouvrir et certificats à gérer | Un tunnel sortant |
| **Refondre un wiki stocké en base** | Aucun fichier à remplacer | Une commande qui publie et garde les révisions |
| **Lire du HEVC sur une TV modeste** | Décodage matériel insuffisant | Une conversion matérielle par le NAS |

### Quel outil pour quelle question ?

| Question | Dashboard | Dozzle | BookStack | Ntfy |
| :--- | :---: | :---: | :---: | :---: |
| Est-ce que tout fonctionne ? | ✅ | | | |
| Quel service consomme le plus ? | ✅ | | | |
| Pourquoi ce conteneur plante-t-il ? | | ✅ | | |
| Comment l'avais-je réparé ? | | | ✅ | |
| Un nouveau film est-il arrivé ? | ✅ | | | ✅ |

---

## Feuille de route

- [ ] **Connexion unique (SSO)** pour tous les services
- [ ] **Gestionnaire de mots de passe** hébergé à la maison
- [ ] **Cloud partagé** pour les fichiers et les photos
- [ ] **Écran e-paper** pour afficher les investissements
- [ ] **Export SQL automatique** avant chaque sauvegarde
- [ ] **Alerte Ntfy** en cas d'échec d'une sauvegarde

---

## Sécurité et confidentialité

- **Aucun secret dans ce dépôt.** Mots de passe, jetons et clés restent sur le NAS.
- **Moindre exposition.** Deux services publics, tout le reste derrière le VPN.
- **Ports non publiés.** La correspondance réelle entre services et ports est volontairement omise.

```ini
# Exemple de .env : valeurs fictives
APP_URL=https://wiki.mon-domaine.tld
DB_USERNAME=utilisateur_admin
DB_PASSWORD=[MOT_DE_PASSE_MASQUÉ]
TUNNEL_TOKEN=[JETON_MASQUÉ]
```

<div align="center">
<br>

Projets réalisés avec l'aide de l'IA (Claude Code) · [Voir mes autres dépôts](https://github.com/S1moxi11?tab=repositories)

</div>
