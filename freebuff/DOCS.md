# Freebuff CLI

Terminal web contenant la CLI [Freebuff](https://freebuff.com/cli) : un agent de code qui lit,
modifie et teste des fichiers dans le dossier où vous le lancez.

## Première connexion

1. Ouvrez **Freebuff** dans la barre latérale de Home Assistant.
2. Tapez `freebuff login` puis Entrée.
3. Un lien `https://freebuff.com/login?...` s'affiche. Copiez-le (ou cliquez avec Ctrl/Cmd + clic)
   et ouvrez-le sur votre téléphone ou votre ordinateur, puis connectez-vous.
4. Revenez au terminal : il passe tout seul à l'état connecté.

Le panneau est réservé aux comptes **administrateurs** (`panel_admin: true`) : le terminal tourne
en root avec `/homeassistant` et `/share` montés en lecture/écriture, il n'est donc pas proposé aux
autres comptes de l'instance, qui ne voient pas l'icône.

La session est stockée dans `/data/freebuff/.config/manicode/credentials.json` : elle survit aux redémarrages et aux mises à jour de l'add-on.
Pour la révoquer, tapez `freebuff logout`.

## Travailler sur vos add-ons

```bash
cd /local_apps
ls
cd /local_apps/mon-add-on
freebuff
```

Les dossiers accessibles depuis l'add-on :

| Chemin | Contenu | Accès |
| --- | --- | --- |
| `/local_apps` | vos add-ons locaux (dossier `/addons` de HA) | lecture/écriture |
| `/homeassistant` | votre configuration Home Assistant | lecture/écriture |
| `/share` | dossier partagé (pratique pour cloner un dépôt GitHub) | lecture/écriture |
| `/data` | données persistantes de l'add-on | lecture/écriture |

Pour un dépôt GitHub, clonez-le plutôt dans `/share` :

```bash
cd /share
git clone https://github.com/mon-compte/mon-projet.git
cd mon-projet
freebuff
```

Git vous demandera un **token personnel** (GitHub → Settings → Developer settings → Personal access tokens)
comme mot de passe, ce qui est normal : les add-ons ne peuvent pas ouvrir de navigateur pour un OAuth.

Si vous renseignez l'option `github_token`, ce token est utilisé automatiquement par `git` : les
`push` et `pull` vers GitHub fonctionnent sans rien saisir, y compris pour l'agent. Le token doit
autoriser le contenu (`Contents: read/write`) sur les dépôts concernés.

## Sauvegardes

Home Assistant inclut le dossier `/data` de chaque add-on dans ses sauvegardes. Celui de Freebuff
grossit vite : la CLI y télécharge un navigateur Playwright et garde le cache de npm — 747 Mo à eux
deux, sur 952 Mo mesurés ici. `backup_exclude` dans `config.yaml` les écarte, parce qu'ils se
reconstruisent d'eux-mêmes au prochain besoin :

| Chemin | Taille | Contenu | Sauvegardé |
| --- | --- | --- | --- |
| `/data/freebuff/.cache` | 658 Mo | navigateurs Playwright | non |
| `/data/freebuff/.npm` | 89 Mo | cache npm | non |
| `/data/freebuff/projects` | 68 Mo | conversation par dossier de travail | oui |
| `/data/freebuff/.config/manicode` | 138 Mo | session, réglages, CLI auto-téléchargée | oui |
| `/data/freebuff/message-history.json`, `/data/options.json` | — | historique, vos options | oui |

Les données de l'add-on passent ainsi d'environ 368 Mo à **66 Mo compressés** par sauvegarde. Rien à
configurer : le réglage est dans le manifeste de l'add-on, donc il vaut pour **toutes** les
sauvegardes, y compris celles que Home Assistant crée lui-même depuis **Paramètres → Système →
Sauvegardes**, celles d'un autre add-on (Samba Backup, Google Drive Backup) et celles d'une
intégration comme Auto Backup. Seuls des caches sont exclus : une restauration retrouve votre
session, votre historique, vos options et le contenu de `projects/`.

### Écarter l'add-on d'une sauvegarde

`backup_exclude` ne retire pas la couche Docker de l'add-on : construit sur l'appareil (aucune image
publiée), il embarque `image.tar`, environ **1,5 Go** depuis que l'image contient les chaînes de
compilation (0.2.21), exporté à chaque sauvegarde. Le seul moyen de
l'éviter est d'exclure l'add-on entier, à faire dans votre automatisation de sauvegarde. Avec
l'intégration **Auto Backup** et le blueprint `jcwillox/automatic_backups.yaml` :

1. ouvrez l'automatisation, puis **Options avancées** ;
2. dans **Backup Action (Optional)**, donnez une action `auto_backup.backup` qui reprend `name`,
   `encrypted`, `password`, `keep_days` et `location` du blueprint, en ajoutant
   `exclude_addons: ["Freebuff CLI"]` ;
3. décochez **Use Backup Action for Hourly Backups Only** : coché (valeur par défaut), votre action
   ne servirait qu'aux sauvegardes de 3 h et la sauvegarde quotidienne resterait complète.

```yaml
action: auto_backup.backup
data:
  name: "{{ name }}"
  encrypted: "{{ encrypted }}"
  password: "{{ password }}"
  keep_days: "{{ keep_days }}"
  location: "{{ location }}"
  exclude_addons:
    - Freebuff CLI
```

Le nom est celui affiché dans la boutique (**Freebuff CLI**), pas le slug `dc337d8e_freebuff`. Seul
`exclude_addons` ne vide pas la sauvegarde : elle devient « partielle » mais garde tous les autres
add-ons et tous les dossiers. Si le journal affiche `Addon '...' does not exist`, le nom ne
correspond à aucun add-on installé — la sauvegarde reste complète, sans erreur.

Autre gain possible, en modifiant votre copie du dépôt : ajouter
`/data/freebuff/.config/manicode/freebuff` à `backup_exclude` y retire la CLI que Freebuff a
téléchargée elle-même (~138 Mo, ~45 Mo compressés) ; après une restauration, la version installée au
build prend le relais.

## Options

| Option | Description |
| --- | --- |
| `git_name` | Nom utilisé pour les commits créés par l'agent |
| `git_email` | E-mail utilisé pour les commits créés par l'agent |
| `extra_packages` | Paquets Debian à installer au démarrage, en plus de ceux de l'image (ex. `cmake`, `python3-dev`, `ruby`, `php-cli`, `rustc` + `cargo`, `jadx`) |
| `github_token` | Jeton d'accès GitHub utilisé par `git` pour push/pull sans saisie manuelle (facultatif) |
| `home_assistant_url` | Adresse de votre instance, ex. `http://homeassistant:8123` ou `https://ha.exemple.ca` (facultatif, défaut `http://homeassistant:8123`) |
| `home_assistant_port` | Port de l'API si l'URL n'en contient pas (facultatif, défaut `8123`) |
| `home_assistant_token` | Jeton d'accès longue durée d'un compte Home Assistant dédié (facultatif, secret) |
| `ha_mcp_enabled` | Bascule du serveur MCP Home Assistant (défaut `true`) |
| `ha_mcp_url` | URL du serveur MCP de Home Assistant autre que `/api/mcp` de votre instance, ex. HA-MCP sur `http://homeassistant.local:9584/private_…` (facultatif) |
| `ha_mcp_token` | Jeton demandé par ce serveur, s'il diffère du jeton longue durée (facultatif, secret) |
| `n8n_mcp_enabled` | Bascule du serveur MCP d'un add-on n8n (défaut `false`) |
| `n8n_mcp_url` | URL du serveur MCP n8n, ex. `http://6560bdea-hass-n8n:5678/mcp-server/http` (facultatif) |
| `n8n_mcp_token` | Clé API n8n utilisée comme jeton `Bearer` (facultatif, secret — un jeton Home Assistant y donne `401 unknown-issuer`) |
| `mcp_url` | **Dépréciée** — remplacée par `ha_mcp_url`, reprise tant que celle-ci est vide (migration) |
| `mcp_token` | **Dépréciée** — remplacée par `ha_mcp_token`, reprise tant que celle-ci est vide (migration) |

Les options `home_assistant_*` et `*_mcp_*` sont lues **au démarrage de l'add-on** : redémarrez l'add-on
après les avoir modifiées. Elles ne sont jamais écrites dans un fichier de l'add-on — les jetons ne
vivent que dans l'environnement du terminal, comme `github_token`.

La page de configuration masque les champs `password` : on ne peut pas relire un jeton enregistré.
Le journal donne donc, à chaque démarrage, l'empreinte de chacun — longueur et émetteur `iss` du JWT,
jamais la valeur :

```
INFO: Empreinte des jetons MCP : ha_mcp_token=183 caractères (iss 6750ad00…), n8n_mcp_token=272 caractères (iss n8n)
```

C'est ce qui distingue un jeton Home Assistant d'une clé n8n (même forme, longueur différente) et
qui révèle une valeur collée dans le mauvais champ. Si `n8n_mcp_token` est identique au jeton Home
Assistant, le démarrage le signale aussi : n8n le refuse avec `401 unknown-issuer`.

Les bascules `ha_mcp_enabled` et `n8n_mcp_enabled` servent exactement à cela : mettre un serveur en
pause sans effacer son URL ni son jeton. Une bascule à `false` retire l'entrée du fichier MCP et
laisse les identifiants en place pour la réactivation.

Les anciennes options `mcp_url`/`mcp_token` sont **conservées le temps de la migration** : tant que
`ha_mcp_url` et `ha_mcp_token` sont vides, l'add-on reprend leurs valeurs, donc rien n'est perdu à la
mise à jour. Recopiez-les dans les nouvelles options puis videz les anciennes — l'avertissement du
journal cesse alors. Dès que `ha_mcp_url` et `ha_mcp_token` sont renseignées (vérifiable dans
`/data/options.json`), vider les anciennes est sans effet sur le comportement : le repli ne s'active
que si les deux nouvelles sont vides, et cela retire deux champs de la page de configuration. Elles
restent déclarées dans `config.yaml` parce que le Supervisor supprime de `options.json` toute option
absente du schéma : les retirer tout de suite aurait effacé l'URL avant la reprise.

## Compiler et exécuter d'autres langages

L'agent lit et modifie du code dans n'importe quel langage ; pour l'exécuter, l'image embarque depuis
la 0.2.21 :

| Outil | Ce qu'il permet |
| --- | --- |
| `build-essential` | `gcc`, `g++`, `make`, `patch` : C, C++, `make`, extensions natives de npm (`node-gyp`) |
| `python3`, `python3-venv` | Python 3.11, environnements virtuels |
| `openjdk-17-jdk-headless` | `java` et `javac` : compiler et lancer du Java, apktool, jadx |

Les deux composants Java sont *headless* : ni interface graphique ni polices, mais compilation et
exécution complètes. Node.js, npm, `git`, `jq`, `curl`, `nano` et `tmux` sont déjà là (voir les
README).

**Python** : Debian marque son Python « géré par le système » (PEP 668), donc `pip install` seul
répond `externally-managed-environment`. Passez par un environnement virtuel :

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
```

**Le reste** s'ajoute avec l'option `extra_packages`, en noms de paquets Debian : `cmake` (projets
CMake), `python3-dev` (en-têtes pour compiler des extensions), `ruby`, `php-cli`, `rustc` et
`cargo`, `golang`, `jadx`, `apktool`. Deux choses à savoir :

- ces paquets sont installés à **chaque démarrage** (`apt-get update` puis `apt-get install`), soit
  quelques secondes de plus au boot, et ils vivent dans la couche du conteneur : une reconstruction
  ou une mise à jour de l'add-on les efface, le démarrage suivant les remet ;
- pour un outil utilisé tous les jours, ajoutez-le plutôt au `Dockerfile` de votre copie du dépôt :
  une seule installation, au build, et rien à attendre au démarrage.

Le JDK satisfait déjà la dépendance Java de `jadx` et `apktool` : `extra_packages: ["jadx", "apktool"]`
ne retélécharge donc pas un runtime de 200 Mo. Pour n'avoir que l'exécution, remplacez
`openjdk-17-jdk-headless` par `openjdk-17-jre-headless` dans le `Dockerfile` : 75 Mo de moins, sans
`javac`.

## Raccourcis du terminal

Ces commandes sont disponibles dans le terminal, définies au démarrage dans `/etc/profile.d` :

| Commande | Effet |
| --- | --- |
| `fr` | lance l'agent dans le dossier courant, avec `--trust-agents` (équivalent de `freebuff --trust-agents`) |
| `ex` | arrête l'add-on depuis le terminal (court pour *exit*), comme le bouton **Arrêter** de Home Assistant |
| `apps` | liste les add-ons installés (slug, nom, état) |
| `applog <slug\|core\|supervisor\|host>` | journaux : 200 dernières lignes par défaut, un nombre en second argument |
| `cmds` (alias `aide`) | rappel de toutes les commandes du terminal, en français et en anglais ; la bannière d'ouverture ne garde que l'essentiel |

`fr` charge `.agents/` — dont le `mcp.json` écrit par l'add-on — sans reposer la question à chaque
démarrage. Pour changer de dossier, `cd` puis `fr`.

`ex` appelle l'API du Supervisor (`POST /addons/self/stop`) avec le jeton du conteneur : l'add-on
s'arrête sans repasser par Home Assistant. L'arrêt est propre dans les deux cas — bouton
**Arrêter** ou `ex` : `run.sh` transmet le signal à ttyd et sort avec le code 0, donc l'onglet
**Informations** affiche un arrêt normal au lieu d'un état d'erreur. Si `ex` semble ne rien faire, l'add-on est peut-être déjà arrêté, ou le Supervisor a refusé la requête (elle
n'est alors pas visible, le conteneur n'ayant pas encore été arrêté).

## Journaux des add-ons, de Core et du Supervisor

Le terminal lit les journaux par l'API du Supervisor, qui les rend en texte brut :

| Commande | Contenu |
| --- | --- |
| `apps` | add-ons installés : slug, nom, état |
| `applog <slug>` | 200 dernières lignes de cet add-on |
| `applog <slug> 1000` | 1 000 dernières lignes |
| `applog core` | journal de Home Assistant Core |
| `applog supervisor` | journal du Supervisor |
| `applog host` | journal de l'hôte (systemd) |

`applog` sans argument affiche l'usage et la liste des slugs. Le journal de Core reste aussi lisible
dans `/homeassistant/home-assistant.log`, et l'agent préfère `applog` : une seule commande pour les
trois sources, et le journal du Supervisor n'existe nulle part sur le disque monté.

Pour cela l'add-on déclare `hassio_api: true` et `hassio_role: manager`. Le Supervisor ne sert
`/addons/<slug>/logs`, `/core/logs`, `/supervisor/logs` et `/host/logs` qu'à ce rôle : sans lui,
seul `/addons/self/...` répond, ce qui suffisait à `ex` mais renvoyait `403` sur tout le reste
(constaté en 0.2.18). **Conséquence à connaître** : `manager` abaisse la note de sécurité que Home
Assistant affiche pour l'add-on, et ouvre d'autres chemins que les journaux (`/store`, `/docker`,
`/backups`, `/host`). L'add-on ne s'en sert que pour les journaux, et son panneau reste réservé aux
administrateurs ; si cette permission vous gêne, retirez les deux lignes de `config.yaml` dans
votre copie du dépôt et reconstruisez : `applog` répondra alors `Refuse (HTTP 403)`.

## Langue de l'interface

L'add-on est **bilingue**, français et anglais, sans option à régler :

- la bannière d'ouverture est courte — sept lignes, 34 colonnes au plus : chaque libellé y tient sur
  une seule ligne, français puis anglais côte à côte, au lieu d'être répété deux fois, et aucune
  ligne ne se replie sur un téléphone en portrait. Les commandes `fr` et `ex` sont les mêmes dans
  les deux langues ;
- le rappel complet — raccourcis, dossiers, fichiers, collage — s'affiche à la demande avec `cmds`
  (alias `aide`), dans les mêmes deux langues ;
- le bouton **Coller**, le champ de collage et les boutons **Annuler** / **Envoyer** de la page du
  terminal suivent la langue de l'interface Home Assistant. La page lit d'abord l'attribut `lang`
  de la page qui l'encadre — le Frontend y met la langue du profil utilisateur —, puis
  `selectedLanguage` dans `localStorage`, que le profil ne remplit que si un choix a été enregistré
  sur cet appareil, puis les langues du navigateur, et retombe sur l'anglais. Les libellés se
  mettent à jour sans recharger la page quand la langue change, et l'attribut `lang` de la page
  suit. La version et la langue retenues sont tracées dans la console et dans les attributs
  `data-freebuff-ui` / `data-freebuff-locale` de `<html>`.

**English** — The add-on UI is bilingual. The banner printed in every terminal is short — seven
lines of 34 columns at most, so nothing wraps on a phone held upright — with French and English side
by side on each line (`fr` and `ex` are unchanged); the full reminder (shortcuts, folders, files,
paste) is printed on demand by `cmds` (alias `aide`). The controls injected into the ttyd page
(**Paste**, **Cancel**, **Send**, and the paste field) follow the Home Assistant profile language
(the `lang` attribute of the enclosing Home Assistant page, then `selectedLanguage` in
`localStorage`, which the profile only fills when a choice was saved on that device), then the
browser language, defaulting to English. Labels refresh without a reload when the profile language
changes.

## Téléphone et tablette

La page servie par ttyd reçoit au build un petit fragment (`freebuff/mobile.html`, inséré par
`build-index.mjs`) destiné aux écrans tactiles. ttyd et xterm.js ne sont pas modifiés : ce sont des
styles et des écouteurs d'événements ajoutés à la page.

- **Défilement au doigt** : un glissement vertical sur le terminal est traduit en crans de molette,
  donc reçu comme une vraie molette par le programme du terminal — tmux (`mouse on`, historique de
  50 000 lignes) ou la TUI Freebuff elle-même. La conversation remonte au doigt, avec un peu
  d'inertie quand le geste est rapide ; un geste horizontal reste au navigateur.
- **Mise en page** : la balise `viewport` manquait (iOS affichait la page en 980 px de large puis la
  dézoomait) ; plus de rebond élastique ni de « tirer pour rafraîchir » sur la zone du terminal.
- **Clavier virtuel** : le clavier ne réduit pas la page, il la recouvre — la ligne de saisie et la
  barre d'état de tmux passaient donc dessous. La page prend maintenant la hauteur de la vue
  visuelle (`visualViewport`) et redemande à xterm de recalculer ses lignes quand le clavier
  s'ouvre, se ferme ou tourne l'écran : le terminal se réduit au-dessus du clavier, puis reprend sa
  taille. Au pire, la page se recale une demi-seconde après le clic dans un champ.
- **Claviers à prédiction** : le champ de saisie caché de xterm, déporté hors écran (`left:-9999em`)
  et de taille nulle, est ramené dans la page et fixé à 16 px — c'est ce positionnement qui faisait
  perdre la composition à SwiftKey, et une taille inférieure à 16 px qui déclenchait le zoom
  automatique de Safari. Autocorrection et majuscule automatique sont désactivées (les commandes
  sont sensibles à la casse) et `enterkeyhint="send"` annonce une touche d'envoi.

- **Collage** : un bouton **Coller** (`Paste` en anglais) est fixé en haut à droite du terminal —
  donc au-dessus du clavier, jamais recouvert. Il envoie le presse-papiers au terminal en une fois : plus besoin de
  taper caractère par caractère, ce que le champ de saisie invisible de xterm rendait inévitable au
  doigt. En HTTPS (Ingress), le presse-papiers est lu directement ; si le navigateur refuse l'accès
  (page servie en HTTP, permission refusée), un champ de collage s'ouvre en haut de la page :
  appui long dedans pour coller, puis **Envoyer**. Le texte est transmis comme un collage clavier,
  donc bash/tmux le reçoit d'un bloc et la ligne reste modifiable avant **Entrée**.

Ce qui reste limité par xterm.js : la prédiction s'affiche dans le clavier, pas dans le terminal, et
un mot remplacé par le clavier peut arriver en plusieurs morceaux. Pour les commandes, mieux vaut
taper mot par mot que compter sur l'autocorrection.

Sur ordinateur, `mouse on` réserve le glissement de souris à tmux : pour sélectionner du texte à la
souris, maintenez **Maj** pendant le glissement. `Ctrl+B [` entre dans le mode copie (`q` pour en
sortir).

Ces correctifs sont appliqués au build : après une mise à jour de l'add-on, l'interface est
régénérée à partir de la version de ttyd installée.

## Accès à l'API Home Assistant locale

Créez un compte Home Assistant dédié avec les permissions nécessaires, puis générez pour ce compte
un jeton d'accès longue durée depuis son profil. Enregistrez-le dans `home_assistant_token`.

Le terminal reçoit alors :

| Variable | Valeur |
| --- | --- |
| `HA_URL` | `home_assistant_url` + `home_assistant_port` (ex. `http://homeassistant:8123`) |
| `HA_TOKEN` | le jeton longue durée |
| `HOME_ASSISTANT_TOKEN` | identique à `HA_TOKEN` |
| `HA_PORT` | le port seul |

Sans jeton configuré, `HA_URL` vaut `http://supervisor/core` et `HA_TOKEN` le jeton éphémère du
Supervisor (permission `homeassistant_api`) : l'API reste utilisable, sans secret stocké.

Exemple — vérifier la configuration avant de recharger :

```bash
curl -s -H "Authorization: Bearer $HA_TOKEN" \
     -H 'Content-Type: application/json' -d '{}' \
     "$HA_URL/api/services/homeassistant/check_config"
# {"result": "valid"}  -> on peut recharger
curl -s -X POST -H "Authorization: Bearer $HA_TOKEN" \
     -H 'Content-Type: application/json' -d '{}' \
     "$HA_URL/api/services/automation/reload"
```

Accordez au compte dédié uniquement les accès nécessaires et révoquez son jeton depuis son profil
si besoin.

## Outils MCP (facultatif)

Si votre instance expose un serveur MCP, l'add-on écrit `/local_apps/.agents/mcp.json` au démarrage.
La CLI Freebuff y voit alors les outils MCP de Home Assistant — édition des tableaux de bord,
lecture/écriture des fichiers YAML avec sauvegarde intégrée, `check_config`, traces d'automatisation,
statistiques, recherche d'entités — **en plus** de l'API REST.

Deux serveurs peuvent cohabiter, chacun avec sa bascule : Home Assistant (`ha_mcp_*`, écrit sous le
nom `homeassistant`) et n8n (`n8n_mcp_*`, écrit sous le nom `n8n`). Seuls les serveurs activés et
joignables apparaissent dans le fichier ; l'un peut être en panne sans priver l'agent de l'autre.

L'API REST reste le repli : sans serveur MCP joignable, aucun fichier n'est écrit et l'agent
travaille exactement comme avant. Rien n'est requis dans les options pour les deux premiers cas.

| Serveur MCP | URL | Jeton |
| --- | --- | --- |
| Intégration intégrée **Model Context Protocol** (HA 2025.2+, [page officielle](https://www.home-assistant.io/integrations/mcp_server/)) | `http://homeassistant:8123/api/mcp`, ou une URL par jeu d'outils (ex. `/api/mcp/assist`) | `home_assistant_token` — **défaut, rien à configurer** |
| Composant tiers exposant `/api/mcp` | idem | idem |
| Intégration **MCP Server (HTTP Transport)** (`mcp_server_http_transport`, dépôt Ganhammar) | `http://homeassistant.local:8123/api/mcp_http` | `home_assistant_token` |
| Composant **HA-MCP** in-process (`ha_mcp_tools`, HACS/Marketplace, HA 2026.11+) | URL de connexion de l'entrée *Configure* : `http://<ip>:9584/private_<secret>` ou `https://<domaine>/api/webhook/<id>` | aucun en mode « Secret URL » |
| App **HA-MCP** (`homeassistant-ai/ha-mcp`, port 9584) | `http://homeassistant.local:9584/private_<secret>` (affiché dans les journaux de l'app) | aucun : le chemin secret *est* l'authentification |
| `hass-mcp` (`/api/hass_mcp`) ou `ha-mcp-web` (port 8086, `/mcp`) | l'URL exacte du serveur | `ha_mcp_token` si le serveur en exige un |
| Add-on **n8n** (serveur MCP intégré) | `http://<slug-de-l-add-on>:5678/mcp-server/http` | `n8n_mcp_token` (clé API n8n) |

- **Adresse par défaut** : `home_assistant_url` + `home_assistant_port` + `/api/mcp`. Elle convient à
  l'intégration intégrée comme aux composants qui réutilisent ce chemin, avec le même jeton.
- **Autre serveur** : renseignez `ha_mcp_url` (URL complète, port compris). Sans `ha_mcp_token`,
  aucun en-tête `Authorization` n'est envoyé vers une autre origine — voulu pour HA-MCP, où le jeton
  Home Assistant n'a rien à faire dans un autre conteneur.
- **Aucun secret dans le fichier** : l'en-tête contient `Bearer $HOME_ASSISTANT_TOKEN`, ou
  `Bearer $HA_MCP_TOKEN` / `Bearer $N8N_MCP_TOKEN` pour un serveur d'une autre origine, que la CLI
  résout depuis l'environnement du terminal.
- **Détection** : le fichier n'est écrit que si le serveur répond à une poignée de main MCP (6 s de
  délai maximum). Sinon le journal de l'add-on affiche un avertissement et l'API REST prend le relais.
- **Sans jeton longue durée** : pas de MCP. Le proxy Supervisor (`http://supervisor/core`) ne relaie
  pas `/api/mcp` (réponse 502 constatée), alors que les routes REST fonctionnent.
- **Port** : une URL sans port explicite part sur le port 80. Si l'hôte est celui de Home
  Assistant, l'add-on complète avec `home_assistant_port` et l'écrit dans le journal ; sinon il
  vous prévient. Donnez toujours l'URL complète, port compris.
- **Jeton** : sur la même origine que Home Assistant (même schéma, hôte et port), le jeton longue
  durée est réutilisé sans `ha_mcp_token`. Pour un autre conteneur, renseignez le jeton du serveur :
  sans lui, aucun en-tête n'est envoyé, donc pas de fuite du jeton Home Assistant.
- **n8n** : l'add-on n8n n'est joignable que par son **nom de conteneur** (le port 5678 n'est pas
  publié sur l'hôte) : `http://<slug>:5678/mcp-server/http`, où le slug est celui de l'URL d'ingress
  (`http://homeassistant.local:8123/6560bdea_hass-n8n` → `6560bdea-hass-n8n`). Côté n8n, activez
  l'accès MCP au niveau de l'instance, créez une clé API (l'OAuth demande un navigateur), et cochez
  « Available in MCP » sur chaque workflow à rendre accessible. La création et l'édition de
  workflows demandent n8n 2.13 ou plus récent.
- **Fichier géré** : le fichier appartient à l'add-on tant qu'il porte sa forme exacte. Il est
  réécrit quand les options changent (empreinte dans `/data/mcp-managed.json`, copie de l'ancien
  dans `/data/mcp-backups`), et les fichiers écrits par les versions précédentes sont repris en
  main au premier démarrage.
- **Fichier personnalisé** : dès que vous le modifiez à la main (autre contenu que celui produit
  par l'add-on), il n'est plus touché. Le journal indique alors l'adresse qu'il contient réellement,
  souvent l'ancienne : corrigez l'option ou supprimez le fichier pour le régénérer.
- **Autorisation** : au premier lancement dans un dossier contenant `.agents/`, la CLI demande
  l'autorisation de charger ces fichiers (dont `mcp.json`). Répondez oui une fois ; pour un
  lancement non interactif, `freebuff --trust-agents` l'accepte d'emblée. Si vous préférez ne rien
  charger, refusez : l'agent travaille alors avec la seule API REST, et supprimer
  `/local_apps/.agents/mcp.json` suffit à faire disparaître l'invite.
- **Formes d'URL vérifiées** : l'intégration intégrée (`/api/mcp`, y compris une URL par jeu
  d'outils comme `/api/mcp/assist`), **MCP Server (HTTP Transport)** de Ganhammar (`/api/mcp_http`)
  et **HA-MCP** (app ou composant, chemin secret) produisent le même fichier `mcpServers` en
  `type: "http"` ; seuls l'URL et l'en-tête changent.
- **Un seul serveur par client** : HA-MCP demande explicitement de ne pas cumuler deux installations
  du même serveur (composant, app, Docker, stdio) dans un même client — deux entrées vers le même
  serveur provoquent des blocages. L'add-on n'en écrit jamais deux pour un même serveur ; deux
  serveurs **différents** (Home Assistant et n8n) cohabitent sans problème.
- **Pas de stdio** : l'add-on n'écrit que du transport HTTP. Un serveur lancé par commande
  (`command`/`args`) n'est jamais généré, et l'ajouter à la main rend le fichier « personnalisé » :
  il ne suit alors plus les options.
- **HA-MCP en mode `ha_auth`** : ce mode remplace le chemin secret par une connexion Home Assistant
  (OAuth) ; un en-tête `Bearer` n'y suffit pas. Pour un accès sans jeton, gardez le mode
  « Secret URL » (ou le webhook).
- **Conflit `/api/mcp`** : si l'intégration intégrée et celle de Ganhammar coexistent, Home Assistant
  attribue `/api/mcp` à la première enregistrée — souvent l'intégrée, qui n'expose que les outils
  Assist. Ganhammar lève alors un problème de réparation et ne sert plus que `/api/mcp_http`.
  Renseignez `ha_mcp_url` explicitement pour ne pas dépendre de cet ordre.
- `AGENTS.md` impose à l'agent de sauvegarder avant d'écrire, de valider ensuite, et de ne jamais
  redémarrer Home Assistant ni supprimer quoi que ce soit, y compris via les outils MCP.

## Garde-fous de l'agent

Au démarrage, l'add-on installe `/local_apps/AGENTS.md` : un rappel du contexte (agent dans un
add-on Home Assistant) et des règles que l'agent doit suivre — changements non destructifs,
sauvegarde préalable, validation de la configuration obligatoire avant de poursuivre, restauration
en cas d'échec, pas de redémarrage de Home Assistant.

Ce fichier est réécrit au démarrage tant qu'il commence par la ligne
`<!-- freebuff-addon-guardrails -->`. Si vous écrivez votre propre `AGENTS.md` (autre première
ligne), l'add-on le laisse intact : ajoutez-y vos consignes, elles seront lues par l'agent.

**Portée** : `AGENTS.md` est lu par l'agent lorsqu'il travaille dans `/local_apps` ou un de ses
sous-dossiers. Pour un dépôt cloné dans `/share`, copiez-y le fichier
(`cp /local_apps/AGENTS.md /share/mon-projet/AGENTS.md`) si vous voulez les mêmes garde-fous.

## Notes

- La CLI Freebuff reste interactive et s'utilise dans le terminal web.
- Après une mise à jour de l'add-on, `freebuff` est réinstallé à sa dernière version au build.
- Si vous êtes sur Raspberry Pi / HA Green / HA Yellow (arm64) et que le build échoue,
  retirez `aarch64` de la liste `arch` dans `config.yaml`.
