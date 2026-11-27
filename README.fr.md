# Freebuff pour Home Assistant

[English](README.md) · **Français**

Un add-on qui fournit la CLI [Freebuff](https://freebuff.com/cli) dans un terminal web intégré à Home Assistant,
et peut recevoir un jeton dédié pour accéder à l'API locale de Home Assistant.

[![Ouvrir votre instance Home Assistant et afficher le dialogue d’ajout du dépôt avec l’URL pré-remplie.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fpier-andre%2Ffreebuff-ha-addon) [![Ouvrir votre instance Home Assistant et afficher la page de l’add-on Freebuff.](https://my.home-assistant.io/badges/supervisor_app.svg)](https://my.home-assistant.io/redirect/supervisor_app/?app=dc337d8e_freebuff&repository_url=https%3A%2F%2Fgithub.com%2Fpier-andre%2Ffreebuff-ha-addon)

## Ce que fait l'add-on

- installe Node.js + `freebuff` (CLI officielle, toujours la dernière version au moment du build) ;
- ouvre un terminal web (ttyd + tmux) intégré à Home Assistant via Ingress ;
- monte `/local_apps` (vos add-ons locaux) et `/homeassistant` (votre configuration HA) ;
- garde la session Freebuff dans `/data`, donc vous ne reconnectez pas après un redémarrage ;
- donne à l'agent un accès à l'API Home Assistant : adresse et port configurables, jeton longue durée
  dans un champ secret (ou, à défaut, le proxy Supervisor) ;
- installe `/local_apps/AGENTS.md`, le contexte et les garde-fous de l'agent : changements non
  destructifs, sauvegarde préalable, validation de la configuration avant de poursuivre ;
- ajoute les outils MCP de Home Assistant quand un serveur MCP est disponible — intégration intégrée
  (`/api/mcp`), composant équivalent, ou app HA-MCP du Marketplace via `mcp_url` — pour éditer les
  tableaux de bord, les fichiers YAML avec sauvegarde et les traces ; l'API REST reste le repli ;
- lit les journaux de vos autres add-ons, de Home Assistant Core et du Supervisor depuis le
  terminal (`apps`, `applog <slug|core|supervisor|host>`), d'où `hassio_api` et le rôle `manager` ;
- garde les sauvegardes légères sans aucun réglage : les navigateurs Playwright et le cache npm que
  la CLI télécharge dans `/data` sont déclarés dans `backup_exclude`, environ 300 Mo compressés en
  moins par sauvegarde, quelle qu'en soit l'auteure ; `DOCS.md` indique aussi comment écarter
  l'add-on d'une sauvegarde, couche Docker de ~1,5 Go comprise depuis la 0.2.21 ;
- lance l'agent d'un mot (`fr`, soit `freebuff --trust-agents`) et arrête l'add-on depuis le
  terminal (`ex`) ; l'arrêt est propre dans les deux cas, sans état d'erreur dans l'onglet
  **Informations** ;
- adapte le terminal au téléphone : défilement de la conversation au doigt (glissement traduit en
  crans de molette vers tmux, historique de 50 000 lignes), balise `viewport`, champ de saisie
  compatible avec les claviers à prédiction (SwiftKey, Gboard), hauteur calée sur la vue visuelle
  pour que la ligne de saisie reste au-dessus du clavier, et bouton **Coller** qui évite de taper un
  texte caractère par caractère ;
- parle **français et anglais** : la bannière d'ouverture tient en sept lignes de 34 colonnes au
  plus, donc sans repli sur un téléphone en portrait, chacune en français et en anglais côte à côte,
  et `cmds` (alias `aide`) affiche le rappel complet des commandes à la demande ; les contrôles de la page
  mobile (**Coller**/**Paste**, **Annuler**/**Cancel**, **Envoyer**/**Send**) suivent la langue de
  l'interface Home Assistant, puis celle du navigateur.

## Installation

L'add-on vit dans le dossier `freebuff/` de ce dépôt, et son nom est son identifiant :
`freebuff/config.yaml`, `freebuff/Dockerfile`, `freebuff/run.sh`, `freebuff/DOCS.md`,
`freebuff/CHANGELOG.md` et `freebuff/AGENTS.md` doivent rester ensemble. `repository.yaml` et
`renovate.json` restent à la racine du dépôt.

1. Dans Home Assistant : **Paramètres → Modules complémentaires → Boutique des modules complémentaires**
   → menu ⋮ → **Dépôts** → collez `https://github.com/pier-andre/freebuff-ha-addon` → **Ajouter**.
   Le dépôt doit rester **public** : la boutique clone sans identifiants.

2. L'add-on « Freebuff CLI » apparaît dans la boutique. **Installer**, puis **Démarrer**.
   (Comptez plusieurs minutes pour la première installation : Node.js + Freebuff sont téléchargés.)

3. Home Assistant installe l'add-on sous le nom `dc337d8e_freebuff` : le préfixe `dc337d8e` est le
   début du SHA-1 de l'URL du dépôt, calculé sur l'URL telle que saisie (sans `/` final ni `.git`,
   sinon le préfixe change). Ses données vivent donc dans `/data/apps/data/dc337d8e_freebuff`. Si vous
   passez d'une copie locale installée depuis `/addons` (identifiant `local_freebuff`), déplacez
   `/data/apps/data/local_freebuff` vers `/data/apps/data/dc337d8e_freebuff` avant de démarrer la
   nouvelle installation, sinon vous repartez d'un `/data` vide (historique de conversations et
   configuration Git compris).

### Mises à jour

Le fichier `renovate.json` à la racine du dépôt est lu par l'add-on
[Renovate](https://github.com/pier-andre/renovate-ha-addon) : une mise à jour de dépendance arrive en
pull request avec le `version:` de `freebuff/config.yaml` incrémenté et une ligne ajoutée dans
`freebuff/CHANGELOG.md`. Après fusion, la boutique la propose au prochain « Vérifier les mises à jour ».

4. Ouvrez **Freebuff** dans la barre latérale, puis tapez `freebuff login` et suivez le lien affiché
   sur votre téléphone ou votre ordinateur. Revenez dans le terminal : c'est connecté.

## Utilisation

```bash
cd /local_apps/mon-add-on     # un add-on en cours de développement
fr                            # = freebuff --trust-agents : l'agent démarre
ex                            # arrête l'add-on proprement depuis le terminal
```

Pour un dépôt GitHub classique, clonez-le dans `/share` (ou `/local_apps`) et lancez `freebuff` dedans.

### Comment Freebuff reste gratuit

Freebuff est financé par la **publicité**, et c'est assumé : des bandeaux publicitaires s'affichent
dans la CLI — donc ici, dans le terminal web — **et** dans l'interface de discussion web de Freebuff.
C'est ce qui permet de proposer le service sans abonnement. Prévoyez donc un terminal un peu plus
bavard que la moyenne : ces encarts ne changent rien au fonctionnement de l'agent ni aux fichiers
qu'il lit et modifie, et ils ne demandent aucune action de votre part.

Pour soutenir l'add-on, créez votre compte depuis le lien de parrainage du mainteneur :

<https://freebuff.com/?ref=ref-094f56be-de2b-4d31-aa7e-6e3f6c49bc62&via=rewards_link>

Le compte est gratuit dans tous les cas ; le lien indique seulement que vous venez d'ici.

### Accès à Home Assistant

Enregistrez un jeton longue durée d'un compte Home Assistant dédié dans l'option secrète
`home_assistant_token`. Le terminal le reçoit dans `HOME_ASSISTANT_TOKEN` et `HA_TOKEN`, avec
`HA_URL` construit depuis `home_assistant_url` et `home_assistant_port` (par défaut
`http://homeassistant:8123`). Sans jeton, l'add-on se rabat sur le proxy Supervisor. Limitez les
permissions du compte au strict nécessaire.

### Garde-fous de l'agent

`/local_apps/AGENTS.md` rappelle à l'agent qu'il travaille dans un add-on Home Assistant et lui
impose : changements non destructifs, sauvegarde avant écriture, validation de la configuration
(`homeassistant.check_config`, équivalent de `ha core check`) avant de poursuivre, restauration
immédiate si elle échoue, et interdiction de redémarrer Home Assistant.

## Limites connues

- La CLI Freebuff est interactive et nécessite le terminal web.
- Dépend de l'architecture : `amd64` fonctionne ; `aarch64` (Raspberry Pi, HA Green/Yellow)
  dépend de l'existence d'un binaire Linux ARM côté Freebuff. Si le build échoue sur ARM,
  retirez `aarch64` de la liste `arch` dans `config.yaml`.
- La lecture des journaux des autres add-ons exige `hassio_api: true` et `hassio_role: manager`,
  ce qui abaisse la note de sécurité affichée par Home Assistant : retirez ces deux lignes de
  `config.yaml` et reconstruisez pour ne pas l'accorder, `applog` répondra `HTTP 403`.
- Freebuff est gratuit mais financé par la **publicité** : des bandeaux s'affichent dans la CLI et
  dans l'interface de discussion web (voir [Comment Freebuff reste
  gratuit](#comment-freebuff-reste-gratuit)).
- Cet add-on n'est pas maintenu par Home Assistant ni par Freebuff : c'est un emballage communautaire.
