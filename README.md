# Echoo

**Echoo** est un logiciel d'écoute de musique **auto-hébergé** : vous stockez votre bibliothèque sur votre propre serveur, et vous l'écoutez depuis n'importe quel appareil avec le client Echoo, un peu à la manière d'un Spotify personnel.

Le projet se compose de trois éléments :

- un **serveur Node.js** qui sert la musique, les images et les playlists via WebSocket ;
- un **client** (Godot 4.6) : le lecteur de musique, avec comptes utilisateurs, playlists et mode hors-ligne ;
- un **manager** (Godot 4.6, ou en ligne de commande avec Python) : l'outil d'administration pour remplir la bibliothèque et gérer les utilisateurs.

> **Note importante :** pour modifier le projet Godot, le plugin [godot-sqlite](https://github.com/2shady4u/godot-sqlite) (v4.7) doit être installé dans le dossier `addons/`.

---

## Sommaire

- [Fonctionnalités](#fonctionnalités)
- [Architecture](#architecture)
- [Technologies utilisées](#technologies-utilisées)
- [Structure du dépôt](#structure-du-dépôt)
- [Installation et lancement](#installation-et-lancement)
- [Configuration du serveur](#configuration-du-serveur)
- [Raccourcis clavier](#raccourcis-clavier)
- [Sécurité](#sécurité)
- [Compiler le projet](#compiler-le-projet)

---

## Fonctionnalités

### Client (lecteur)

- **Comptes utilisateurs** : connexion par pseudo et mot de passe ; si le pseudo n'existe pas, le client propose de créer le compte.
- **Recherche** dans toute la bibliothèque (titres, albums, artistes), avec chargement progressif des résultats.
- **Pages artiste et album** pour naviguer dans la bibliothèque.
- **Lecteur complet** : lecture / pause, piste précédente / suivante, barre de progression, volume, lecture aléatoire, répétition et **file d'attente** consultable.
- **Playlists personnelles** : création, suppression, nom, description et image de couverture personnalisés, ajout et retrait de titres, **réorganisation par glisser-déposer**.
- **Trois niveaux de qualité** (faible, moyenne, élevée) : si la qualité demandée n'existe pas pour un titre, le serveur renvoie automatiquement la plus proche disponible.
- **Mode hors-ligne** : téléchargement de titres (ou de listes entières) sur le disque, suppression des fichiers téléchargés, et filtre « Téléchargés » dans la recherche.
- **Gestion du cache** : nombre maximal d'images en mémoire, chargement des images désactivable, lissage des images (mipmaps) optionnel, vidage du cache à la demande.
- **Paramètres** : langue (français / anglais), échelle de l'interface, sortie audio (stéréo, mono, spatial), qualité par défaut, option « commencer à la chanson cliquée », mutualisation des qualités téléchargées.
- **Connexion chiffrée ou non** au choix (`wss` / `ws`), avec avertissement clair en cas de connexion non sécurisée.
- **Notifications** intégrées, **raccourcis clavier**, et mode économie de ressources quand la fenêtre n'a pas le focus.
- Formats audio pris en charge : **MP3, OGG (Vorbis) et WAV**.

### Manager (administration)

- **Création de la base de données** au premier lancement.
- **Gestion de la bibliothèque** : ajout, renommage et suppression d'artistes, d'albums (année, genre, image) et de titres.
- **Import de musiques par qualité** (min / moy / max) avec sélection de plusieurs fichiers, numérotation automatique et suppression d'un nombre de caractères au début des noms de fichiers (pour retirer les numéros de piste, par exemple).
- **Gestion des utilisateurs** : bannissement, débannissement et suppression d'un compte (avec ses playlists et leurs images).
- **Options du serveur** : taille maximale d'envoi de fichier, mode de bannissement, liste blanche d'adresses IP de confiance, échelle de l'interface.
- **Version en ligne de commande** (`manager.py`) pour administrer la bibliothèque sans interface graphique (permet également de spécifier un chemin relatif pour les musiques et images, contrairement à la version graphique).

### Serveur

- Communication **WebSocket** avec envoi des fichiers par morceaux de 64 Kio.
- Base de données **SQLite** (artistes, albums, titres, utilisateurs, playlists).
- **Un seul appareil connecté par compte** à la fois.
- Arrêt à distance en écrivant `1` dans le fichier `stop_server.txt`.

---

## Architecture

```
┌──────────────┐   WebSocket (ws / wss)   ┌────────────────────┐      ┌──────────────┐
│  Client      │ ───────────────────────► │  Serveur Node.js   │ ───► │  SQLite      │
│  (Godot 4)   │ ◄─────────────────────── │  (serveur.mjs)     │      │ server_data  │
└──────────────┘   JSON + fichiers audio  └─────────┬──────────┘      └──────▲───────┘
                                                    │ lit les fichiers       │
                                                    ▼                        │
                                          Musiques et images sur disque      │
                                                                             │
                                          ┌──────────────────────────────────┴───┐
                                          │  Manager (Godot) / manager.py (CLI)  │
                                          └──────────────────────────────────────┘
```

Les échanges client/serveur sont des messages JSON (`{"type": "...", ...}`) terminés par un marqueur de fin, les fichiers (musiques, images) étant envoyés en binaire à la suite. Un système de ping toutes les 5 secondes et un délai d'inactivité de 10 secondes permettent de détecter les connexions perdues.

La base de données contient six tables : `Artistes`, `Albums`, `Musiques`, `Utilisateurs`, `UPlaylists` et `UMusiques`. Les chemins des fichiers audio (une colonne par qualité) et des images y sont stockés.

---

## Technologies utilisées

| Partie | Technologies |
| --- | --- |
| Client et manager (interface) | [Godot Engine](https://godotengine.org/) 4.6, GDScript, moteur de rendu *GL Compatibility* |
| Accès à la base depuis le manager | [godot-sqlite](https://github.com/2shady4u/godot-sqlite) 4.7 |
| Serveur | Node.js, module intégré `node:sqlite`, [`ws`](https://github.com/websockets/ws) (WebSocket), [`argon2`](https://github.com/ranisalt/node-argon2) (hachage des mots de passe) |
| Base de données | SQLite |
| Manager en ligne de commande | Python 3 (modules standard `sqlite3`, `json`, `os`) |
| Internationalisation | Système de traductions de Godot (fichier CSV, français et anglais) |
| Polices | Sofia Pro, Roboto Mono |

---

## Structure du dépôt


Le client et le manager partagent le même projet Godot : au démarrage, l'application ouvre le manager si elle est exportée avec la fonctionnalité personnalisée `manager`, et le client dans tous les autres cas.

---

## Installation et lancement

### Prérequis

- **Serveur** : [Node.js](https://nodejs.org/) **22.13 ou plus récent** (nécessaire pour le module `node:sqlite`).
- **Client et manager** : l'application exportée, ou [Godot](https://godotengine.org/) 4.6 avec le plugin godot-sqlite pour les lancer depuis l'éditeur.
- **Manager en ligne de commande** (optionnel) : Python 3.

### 1. Créer la base de données

1. Lancez le **manager graphique**.
2. Cliquez sur le bouton de création de la base de données : le fichier `server_data.db` est créé dans le dossier de données utilisateur de Godot (sous Windows : `%APPDATA%\Godot\app_userdata\Echoo\`).
3. Ajoutez vos artistes, albums et musiques depuis l'interface.

### 2. Configurer et lancer le serveur

```bash
cd serveur
npm install
```

Renseignez ensuite :

- `chemin_database.txt` : le chemin complet vers votre `server_data.db` ;
- `server_ip.json` : l'adresse IP et le port d'écoute, par exemple `{"ip": "192.168.1.13", "port": 8080}` ;
- `server_settings.txt` : les options du serveur (voir [ci-dessous](#configuration-du-serveur)).

Puis démarrez le serveur **depuis le dossier `serveur/`** (les fichiers de configuration sont lus dans le dossier courant) :

```bash
node serveur.mjs
```

Pour arrêter proprement le serveur, remplacez le contenu de `stop_server.txt` par `1` (vérifié toutes les minutes).

### 3. Se connecter avec le client

1. Lancez le client et cliquez sur **Choisir serveur**.
2. Saisissez l'adresse IP et le port du serveur, puis choisissez le mode de connexion (`wss` ou `ws`).
3. Entrez un pseudo et un mot de passe : si le compte n'existe pas, le client vous propose de le créer.

> **`wss` ou `ws` ?** Le client utilise `wss` (chiffré) par défaut, mais le serveur écoute en `ws` simple. Pour une utilisation sur Internet, placez le serveur derrière un **reverse proxy** qui gère le TLS (nginx par exemple) et ajoutez l'adresse IP de ce proxy dans la `liste blanche ip` pour que les vraies adresses des clients soient prises en compte (en-tête `X-Forwarded-For`). Sur un réseau local de confiance, vous pouvez choisir `ws` dans le client.

### Manager en ligne de commande

Placez `manager.py`, `server_data.db` et `server_settings.txt` dans le même dossier, puis lancez :

```bash
python manager.py
```

Un menu permet d'ajouter ou de supprimer des artistes, des albums et des musiques, et d'activer ou désactiver le mode « chemins relatifs ».

---

## Configuration du serveur

Le fichier `server_settings.txt` est un JSON modifiable à la main ou depuis le manager graphique :

```json
{
  "echelle": 1.0,
  "liste blanche ip": [],
  "mode bannissement": 0,
  "taille envoi fichier": 5,
  "chemins relatifs": 1
}
```

| Option | Description |
| --- | --- |
| `echelle` | Échelle de l'interface du manager. |
| `liste blanche ip` | Adresses IP de confiance (reverse proxies) autorisées à fournir l'adresse réelle du client via `X-Forwarded-For`. |
| `mode bannissement` | `0` : le bannissement s'applique à l'**adresse IP** ; `1` : il s'applique au **compte**. |
| `taille envoi fichier` | Taille maximale (en Mio) des images de playlist envoyées par les utilisateurs. |
| `chemins relatifs` | `1` : les images de playlist sont enregistrées avec un chemin relatif au dossier du serveur ; `0` : avec un chemin absolu. |

---

## Raccourcis clavier

| Touche | Action |
| --- | --- |
| `Espace` | Lecture / pause |
| `→` / `←` | Piste suivante / précédente |
| `R` | Activer / désactiver la répétition |
| `S` | Activer / désactiver la lecture aléatoire |
| `F` | Afficher / masquer la file d'attente |
| `Ctrl` + `→` / `←` | Augmenter / diminuer l'échelle de l'interface |
| `Ctrl` + `L` | Vider les fichiers stockés en mémoire (cache) |

---

## Sécurité

- Les mots de passe sont hachés avec **Argon2** et ne sont jamais stockés en clair.
- Après un mot de passe incorrect, un **délai d'attente** est imposé avant une nouvelle tentative.
- Toutes les requêtes SQL sont **paramétrées**, et chaque action sur une playlist vérifie que l'utilisateur en est bien le propriétaire.
- Le serveur ne sert que les images référencées dans la base de données.
- Toute requête invalide ou non autorisée entraîne la **fermeture immédiate de la connexion**.
- Le bannissement peut se faire par **adresse IP** ou par **compte**.
- Un compte ne peut être connecté que depuis **un seul appareil** à la fois.

---

## Compiler le projet

Le fichier `client manager/export_presets.cfg` contient les presets d'export de Godot :

| Preset | Plateforme |
| --- | --- |
| Client Windows | Windows (`Echoo.exe`) |
| Manager Windows | Windows (`Echoo Server Manager.exe`) |
| Client Linux | Linux (`Echoo.x86_64`) |
| Manager Linux | Linux (`Echoo Server Manager.x86_64`) |
| Web | Navigateur |

Les exports sont générés dans un dossier `build/` situé à trois niveaux au-dessus du projet Godot. Pensez à installer les modèles d'export de Godot 4.6 avant de compiler.
