# Journal des modifications

Ce fichier est complété automatiquement par Renovate : chaque pull request de mise à jour ajoute une
ligne dans « Non publié » et incrémente simultanément le `version:` de `config.yaml`.

## Non publié

- 2026-12-04 — `nodejs/node` 26.13.0 → 26.14.0 (mise à jour mineure)
## 0.2.23
- 2026-11-26 — Bannière d'ouverture allégée : de 22 lignes à 7 lignes de 34 colonnes au plus,
  chaque libellé tenant désormais sur une seule ligne, français et anglais côte à côte, au lieu d'une
  ligne par langue. Sur un téléphone, la bannière passait une trentaine de lignes à l'écran parce que
  chaque libellé de 80 colonnes se repliait. Un premier passage à 45 colonnes repliait encore les
  lignes `fr` et `ex` en portrait : les libellés ont été raccourcis (`lancer / start`,
  `arreter / stop`, `aide / help`), la bannière complète tient maintenant en 34 colonnes.
  Le rappel complet — raccourcis, dossiers montés, fichiers de garde-fous et MCP, collage sur
  téléphone — n'est plus affiché à chaque connexion : il passe derrière `cmds` (alias `aide`),
  appelé à la demande et toujours bilingue. L'exemple `curl` de validation de la configuration
  disparaît de cette aide : l'agent lance lui-même `check_config` avant de recharger, et trois
  lignes de `curl` ne faisaient qu'allonger la sortie.

## 0.2.22
- 2026-11-23 — `backup_exclude` réparé : les motifs absolus (`/data/freebuff/.cache`)
  ne correspondaient jamais au chemin testé par le Supervisor (`Path.match`, ancré à
  droite, appliqué à `/data/addons/data/<slug>/…`), donc la sauvegarde du 2026-11-23
  transportait encore 656 Mo de navigateurs Playwright et 84 Mo de cache npm. Les
  motifs deviennent `*/freebuff/.cache` et `*/freebuff/.npm` : un dossier qui
  correspond n'est pas parcouru, tout son contenu sort de l'archive. Vérifié sur une
  application jetable — arborescence exclue absente, dossier témoin présent.

## 0.2.21
- 2026-11-21 — Chaînes de compilation dans l'image : `build-essential`, `python3` + `python3-venv`
  et `openjdk-17-jdk-headless`. L'agent peut désormais compiler du C/C++, exécuter du Python et
  compiler du Java sortis de la boîte, et `npm install` fonctionne pour les modules à liaison native
  (`node-gyp` a besoin de g++, make et python3). Poids mesurés par simulation apt dans l'image :
  252 Mo en 43 paquets, 27 Mo en 20 paquets et 282 Mo en 25 paquets, soit environ 560 Mo de plus
  qu'en 0.2.20 — le contenu de l'image passe de ~405 Mo à ~965 Mo.
- Le JDK plutôt que le JRE : `openjdk-17-jdk-headless` coûte 75 Mo de plus que
  `openjdk-17-jre-headless`, et la différence est exactement `javac`. Un JRE ne sert qu'à lancer un
  `.jar` (jadx, apktool), pas à compiler le Java que l'agent écrit. Les deux sont *headless*, sans
  interface graphique.
- `python3-venv` est requis, pas décoratif : Debian 12 marque son Python « géré par le système »
  (PEP 668), donc un `pip install` hors environnement virtuel échoue avec
  `externally-managed-environment`. `python3-dev` (+57 Mo) reste dehors : les roues binaires
  couvrent presque toutes les extensions, et `extra_packages` le pose au besoin.
- `cmake` et `pkg-config` (77 Mo), `ruby`, `php-cli`, `rustc`/`cargo` restent dehors :
  `extra_packages` les installe à la demande, et donc les réinstalle à chaque démarrage.
- Conséquence à connaître : l'add-on est construit sur l'appareil, si bien que `image.tar` passe
  d'environ 1,1 Go à ~1,5 Go et alourdit chaque sauvegarde d'autant. L'exclusion de l'add-on
  décrite dans `DOCS.md` cesse d'être une optimisation pour devenir le réglage recommandé.
- L'étage `ttyd-builder` est conservé : il garde `/src/ttyd` hors de l'image finale, et son
  `build-essential` reste indépendant de celui de l'étage final.

## 0.2.20
- 2026-11-21 — Sauvegardes allégées, sans réglage : `backup_exclude` retire des sauvegardes les
  navigateurs Playwright (`/data/freebuff/.cache`, 658 Mo) et le cache npm (`/data/freebuff/.npm`,
  89 Mo), qui se retéléchargent d'eux-mêmes. Mesuré ici : les données de l'add-on passent de 952 Mo
  à 205 Mo bruts, soit d'environ 368 Mo à **66 Mo compressés** par sauvegarde. Cela vaut pour
  **toutes** les sauvegardes, y compris celles que Home Assistant déclenche lui-même ou qu'un autre
  add-on crée : c'est le seul mécanisme que l'add-on peut poser pour ceux qui ne configurent rien.
  La session, l'historique, `projects/` et les options restent sauvegardés.
- Exclure l'add-on entier reste la seule façon d'éviter aussi sa couche Docker (`image.tar`, ~1,1 Go,
  exportée à chaque sauvegarde puisque l'add-on est construit sur l'appareil) ; `DOCS.md` explique
  comment faire avec l'intégration Auto Backup et le blueprint `jcwillox`. Les deux se complètent.

## 0.2.19
- 2026-11-21 — Journaux accessibles depuis le terminal : `apps` liste les add-ons installés,
  `applog <slug>` lit les leurs, `applog core|supervisor|host` ceux de Home Assistant, du
  Supervisor et de l'hôte. L'API Supervisor ne sert ces chemins qu'aux add-ons déclarant
  `hassio_api: true` et `hassio_role: manager` : sans eux, seuls `/addons/self/...` et `/info`
  répondaient (`403` constaté sur `/addons`, `/core` et `/supervisor`). Le rôle abaisse la note de
  sécurité de l'add-on, d'où la note dans DOCS.md et dans les limites connues des deux README.
  `AGENTS.md` gagne une section « Journaux » : lecture libre, jamais de jeton recopié, pas de
  redémarrage pour « voir les logs ».

## 0.2.18
- 2026-11-16 — Correctif de détection de langue : la page ne consultait que `selectedLanguage` dans
  `localStorage`, or le profil Home Assistant ne remplit cette clé que si une langue a été choisie
  sur l'appareil. Un profil en anglais sur un téléphone en français restait donc en français. La
  page lit désormais d'abord l'attribut `lang` de la page Home Assistant qui l'encadre, puis
  `selectedLanguage` (cette page puis le parent), puis les langues du navigateur. Version et source
  de la langue tracées dans `data-freebuff-ui` / `data-freebuff-locale` et dans la console.

## 0.2.17
- 2026-11-16 — Interface bilingue, français et anglais : la bannière du terminal répète chaque ligne
  en anglais (`fr` et `ex` inchangés) et les contrôles de la page mobile — **Coller**/**Paste**,
  champ de collage, **Annuler**/**Cancel**, **Envoyer**/**Send** — suivent la langue du profil Home
  Assistant (`selectedLanguage` dans `localStorage`), puis celle du navigateur, avec l'anglais par
  défaut. Les libellés et l'attribut `lang` de la page se mettent à jour sans rechargement quand la
  langue change.

## 0.2.16
- 2026-11-15 — Arrêt propre : `run.sh` lance ttyd en arrière-plan et relaie SIGTERM/SIGINT, puis
  sort avec 0. Sans trappe, bash (PID 1) diffère le signal tant que ttyd tourne, le conteneur est
  tué au bout du délai de grâce (code 137) et l'onglet **Informations** affiche un état d'erreur
  après un arrêt depuis le bouton **Arrêter**.
- Raccourcis du terminal : `fr` lance `freebuff --trust-agents`, `ex` (*exit*) arrête l'add-on depuis
  le terminal via l'API du Supervisor (`POST /addons/self/stop`).
- Bouton **Coller** fixé en haut de la page mobile : lecture du presse-papiers en HTTPS, sinon champ
  de collage hors de portée du clavier. Le texte part d'un bloc via `window.term.paste()` au lieu
  d'être tapé caractère par caractère — le champ de saisie de xterm, invisible, ne permettait aucun
  appui long.
- Clavier mobile : la page prend la hauteur de `visualViewport` et xterm recalcule ses lignes à
  l'ouverture du clavier. La hauteur de `html`/`body` était figée à 100 % et le clavier ne réduit pas
  la page : la ligne de saisie, en bas, restait sous le clavier, sans cible pour l'appui long.

## 0.2.15
- 2026-11-13 — Sur la voie de migration, `HA_MCP_TOKEN` est de nouveau exporté vers le terminal : le
  fichier `.agents/mcp.json` référence `$HA_MCP_TOKEN` alors que `ha_mcp_token` est encore vide, et
  sans le repli sur `mcp_token` la variable n'était jamais exportée — l'en-tête `Authorization`
  partait donc sans jeton et le serveur MCP répondait 401, sans indice dans le journal.
- L'empreinte de chaque jeton MCP est écrite au démarrage (longueur et émetteur `iss` du JWT, jamais
  la valeur). La page de configuration masque les champs `password` : c'était le seul moyen de voir
  qu'une valeur avait été collée dans le mauvais champ.
- Avertissement explicite lorsque `n8n_mcp_token` contient le jeton Home Assistant, que n8n refuse
  avec `401 unknown-issuer` : un jeton HA et une clé n8n ont la même forme, rien ne les distingue à
  l'œil dans un champ masqué.

## 0.2.14
- 2026-11-13 — Deux serveurs MCP peuvent cohabiter dans `/local_apps/.agents/mcp.json` : Home
  Assistant (`homeassistant`) et un add-on n8n (`n8n`). Seuls les serveurs activés et joignables sont
  écrits ; un serveur en panne n'empêche plus l'autre d'être disponible.
- Options renommées `mcp_url`/`mcp_token` → `ha_mcp_url`/`ha_mcp_token`, et nouvelles
  `n8n_mcp_url`/`n8n_mcp_token`. Les valeurs enregistrées sous les anciens noms sont reprises au
  premier démarrage, avec un avertissement invitant à les recopier.
- Les anciennes options restent déclarées dans `config.yaml` le temps de cette migration : le
  Supervisor supprime de `options.json` toute option absente du schéma, ce qui aurait effacé l'URL
  et le jeton enregistrés avant que l'add-on puisse les reprendre. Rien à ressaisir à la mise à
  jour, et l'avertissement disparaît une fois `ha_mcp_url`/`ha_mcp_token` renseignées.
- Bascule par serveur : `ha_mcp_enabled` (défaut `true`) et `n8n_mcp_enabled` (défaut `false`)
  mettent un serveur en pause sans effacer son URL ni son jeton. Les deux à `false` retirent le
  fichier géré, après sauvegarde dans `/data/mcp-backups`.
- Jetons accessibles au terminal sous `HA_MCP_TOKEN` et `N8N_MCP_TOKEN` (le jeton longue durée reste
  `HOME_ASSISTANT_TOKEN`) ; un serveur d'une autre origine ne reçoit jamais le jeton Home Assistant.
- Journal plus précis : un `HTTP 404` sur `n8n_url` rappelle que l'accès MCP doit être activé côté
  n8n et que l'URL finit par `/mcp-server/http`.

## 0.2.13
- 2026-11-13 — Jeton MCP : sur la même origine que Home Assistant, le fichier référence de nouveau
  `$HOME_ASSISTANT_TOKEN`, que `run.sh` exporte toujours. Depuis le passage à `mcp-config.sh`,
  l'export de `$MCP_TOKEN` restait dans le sous-shell et le terminal ne le voyait plus : l'en-tête
  partait vide, d'où un « Login attempt failed » dans Home Assistant à chaque connexion de la CLI.
- `run.sh` exporte désormais `mcp_token` dans le shell dont hérite le terminal, pour les serveurs
  MCP d'une autre origine qui en demandent un.

## 0.2.12
- 2026-11-13 — Correction du fichier MCP : `/local_apps/.agents/mcp.json` suit désormais les
  options. Il était écrit une seule fois puis considéré comme « personnalisé », si bien qu'un
  changement de `mcp_url` laissait la CLI brancher l'ancienne adresse.
- Le fichier n'est réécrit que s'il a été écrit par l'add-on : empreinte conservée dans
  `/data/mcp-managed.json`, plus reprise en main des fichiers des versions précédentes
  (forme reconnaissable), avec sauvegarde dans `/data/mcp-backups` avant toute réécriture.
  Un fichier modifié à la main reste intact et le journal indique l'adresse réellement utilisée.
- `mcp_url` sans port explicite mais sur l'hôte de Home Assistant (`http://homeassistant.local/api/mcp_http`)
  reçoit `home_assistant_port` au lieu de partir sur le port 80 ; le journal le signale.
- Même instance MCP que Home Assistant : le jeton longue durée est réutilisé automatiquement pour
  `/api/mcp_http`, sans renseigner `mcp_token` ni exposer le jeton à un autre conteneur (comparaison
  de l'origine, schéma et port compris).
- Échec de connexion journalisé avec sa cause (`HTTP 401`, délai dépassé, injoignable) et rappel de
  l'adresse encore inscrite dans le fichier.
- Documentation : fichier géré, autorisation `.agents/` au premier lancement.

## 0.2.11
- 2026-11-13 — Téléphone et tablette : la page servie par ttyd reçoit au build un fragment
  (`mobile.html`, inséré par `build-index.mjs`) qui ajoute la balise `viewport` manquante, le
  défilement de la conversation au doigt (glissement traduit en crans de molette, avec inertie) et un
  champ de saisie compatible avec les claviers à prédiction — sans modifier ttyd ni xterm.js.
- `tmux.conf` : `mouse on` (molette et défilement tactile entrent en mode copie) et historique de
  50 000 lignes, pour remonter une longue conversation de l'agent.
- Le champ de saisie caché de xterm est ramené dans la page et fixé à 16 px : iOS y plaçait mal le
  curseur d'IME puisqu'il était déporté hors écran, et un champ plus petit déclenchait le zoom
  automatique de Safari.
- Soupape de sûreté : si la page ne peut pas être personnalisée, l'add-on sert l'interface d'origine
  de ttyd et le signale au démarrage au lieu de refuser de démarrer.

## 0.2.10
- 2026-11-13 — Outils MCP facultatifs : au démarrage, l'add-on écrit
  `/local_apps/.agents/mcp.json` (format `mcpServers`, transport `http`) pour que la CLI Freebuff
  dispose des outils MCP de Home Assistant — tableaux de bord, fichiers YAML avec sauvegarde,
  `check_config`, traces, statistiques — en plus de l'API REST.
- Un seul fichier couvre les montages courants : intégration intégrée `mcp_server` et composants
  exposant `/api/mcp` (adresse dérivée de `HA_URL`, jeton longue durée), app HA-MCP du Marketplace
  (port 9583, chemin secret, sans jeton) et serveurs `hass-mcp` / `ha-mcp-web` via `mcp_url`.
- Nouvelles options `mcp_url` et `mcp_token`. Aucun secret n'est écrit dans le fichier : l'en-tête
  contient `Bearer $HOME_ASSISTANT_TOKEN` ou `Bearer $MCP_TOKEN`, résolu par la CLI.
- Le fichier n'est écrit que si le serveur répond à une poignée de main MCP, et reste intact s'il a
  été personnalisé. Sinon un avertissement s'affiche et l'API REST prend le relais.
- Sans jeton longue durée, MCP est ignoré : le proxy Supervisor ne relaie pas `/api/mcp`
  (502 constaté), ce qui n'affecte pas les routes REST.
- `AGENTS.md` : section MCP (sauvegarde avant écriture, `check_config` après, jamais de redémarrage
  ni de suppression via les outils MCP).

## 0.2.9
- 2026-11-13 — Retrait des derniers restes de l'API tierce : `patches/` (correctif Freebuff2API et
  son mode d'emploi) est supprimé, plus aucun fichier de l'add-on ne s'y réfère.
- L'accès à l'API Home Assistant est configurable : nouvelles options `home_assistant_url` et
  `home_assistant_port` (défaut `http://homeassistant:8123`), pour une instance derrière un reverse
  proxy ou en HTTPS. `home_assistant_token` reste un champ secret, jamais écrit sur le disque.
- Sans jeton longue durée configuré, `HA_URL`/`HA_TOKEN` pointent vers le proxy Supervisor
  (`http://supervisor/core`, permission `homeassistant_api`) pour que la validation de configuration
  fonctionne dès l'installation.
- Ajout de `AGENTS.md` : contexte et garde-fous remis à l'agent (changements non destructifs,
  sauvegarde préalable, validation `check_config` obligatoire et restauration en cas d'échec).

## 0.2.8
- 2026-11-13 — Retrait de l'API tierce optionnelle et de ses sources et options associées.
- Ajout d'une option secrète pour injecter un jeton Home Assistant longue durée dans l'environnement du terminal.

## 0.2.6
- 2026-11-12 — `nodejs/node` 22.23.4 → 26.13.0 (mise à jour majeure)
  - Node.js 25 et suivants lient leurs binaires Linux à `libatomic` : l'image installe désormais `libatomic1`, sans quoi `node` ne démarre pas.

## 0.2.5
- 2026-11-12 — `nodejs/node` 22.11.0 → 22.23.4 (mise à jour mineure)

## 0.2.4
- fix installation initiale github avec chemin manquant bloquant la première exécution

## 0.2.3

- Le panneau est désormais réservé aux comptes administrateurs (`panel_admin: true`). Le terminal
  donne un accès root au dossier de configuration de Home Assistant ; il n'a pas à être ouvert aux
  autres comptes de l'instance. Reconstruction nécessaire pour que le réglage prenne effet.

## 0.2.2

- Icône du panneau remplacée : `mdi:console-line` (une invite de terminal) au lieu de
  `mdi:robot-happy-outline`, pour que l'icône de la barre latérale dise ce que fait l'add-on.

## 0.2.1

- L'add-on vit maintenant dans le dossier `freebuff/` du dépôt, à côté de son `CHANGELOG.md` : c'est
  la disposition attendue par la boutique Home Assistant et par le modèle `renovate.json` du dépôt.
- Correction de l'ordre d'initialisation : `export HOME=/data/freebuff` s'exécute désormais avant
  `git config`, donc l'identité Git et l'aide d'authentification du jeton GitHub sont écrites dans
  `/data` et survivent aux redémarrages de l'add-on.
- Ajout de `renovate.json` à la racine du dépôt : mises à jour de Node.js et de ttyd, incrément de
  version et ligne de journal automatiques.

## 0.2.0

- Nouvelle option `github_token` : jeton GitHub utilisé par `git` pour les `push` et `pull` sans
  saisie manuelle, y compris pour l'agent.
- URL du dépôt corrigée dans `config.yaml`, `repository.yaml` et `DOCS.md`.

## 0.1.0

- Version initiale : terminal web (ttyd + tmux) et CLI Freebuff.
