# Sites Quark — extension de recherche pour Quark

**Extension officielle de [Quark](https://github.com/Matheotaku4/Quark).** Un
seul fichier JSON, sans code exécutable, qui réactive la recherche sur les huit
sites : GameBounty, AnkerGames, AstralGames, Kryoto, Online-Fix, scene.cat,
Arkona et ZeiGames. Tous sont décrits par les trois drivers génériques `json`,
`html` et `flow` : le launcher ne contient plus aucun code propre à un site.

<p>
  <a href="https://matheotaku4.github.io/Quark/">Site de Quark</a> ·
  <a href="https://github.com/Matheotaku4/Quark/wiki">Documentation</a> ·
  <a href="https://github.com/Matheotaku4/Quark/releases">Télécharger Quark</a> ·
  <a href="https://matheotaku4.github.io/Quark-sites-extension/">Page de l'extension</a>
</p>

`MIT` · `schemaVersion 1` · `8 sites` · `0 code exécuté`

---

## Pourquoi cette extension ?

Depuis Quark 2.1, la recherche de sites est **désactivée par défaut** : Quark ne
contacte aucun site de téléchargement tant qu'aucune extension n'est installée.
Ce dépôt fournit le manifeste qui réactive les huit sites. Chaque site y est
entièrement décrit : requêtes, en-têtes navigateur, sélecteurs, étapes
multi-appels et cache. Un correctif de site se fait dans ce dépôt, puis par une
actualisation de l'extension dans Quark — sans mise à jour du launcher.

La version **2.0.0** du manifeste utilise le driver `flow`, disponible à partir
de **Quark 3.5.0**. Pour Quark 3.4.x, utilisez la version 1.2.0 du fichier dans
l'historique Git du dépôt.

Sans extension ajoutée dans **Réglages → Extensions**, aucune recherche n'est
envoyée et aucune requête réseau n'est faite.

## Installation en 30 secondes

Colle l'URL brute du manifeste dans **Réglages → Extensions** de Quark, puis
clique sur **Ajouter** :

```text
https://raw.githubusercontent.com/Matheotaku4/Quark-sites-extension/main/quark-sites.json
```

Les huit sites apparaissent dans la recherche multi-sites, groupés sous
GameBounty, AnkerGames, AstralGames, Kryoto, Online-Fix, scene.cat, Arkona et
ZeiGames. Le même onglet permet d'actualiser ou de retirer l'extension. Aucun
fichier de configuration n'est à modifier.

## Les huit sites

| Identifiant | Site | Hôte | Driver |
| --- | --- | --- | --- |
| `gamebounty` | GameBounty | `gamebounty.st` | `json` |
| `ankergames` | AnkerGames | `ankergames.net` | `flow` |
| `astralgames` | AstralGames | `astralgames.net` | `flow` |
| `kryoto` | Kryoto | `kryo.to` | `json` |
| `onlinefix` | Online-Fix | `online-fix.me` | `html` |
| `scenecat` | scene.cat | `scene.cat` | `html` |
| `arkona` | Arkona | `arkona.dev` | `json` |
| `zeigames` | ZeiGames | `zeigames.com` | `html` |

Aucun identifiant n'est imposé par Quark : chaque entrée est indépendante et
peut être corrigée ou renommée dans ce manifeste.

### Détail par site

- **GameBounty** (`json`) : API `/api/v1/search` avec `User-Agent` navigateur.
- **Kryoto** (`json`) : API `/api/games/search`, détail `developer` et `year`.
- **Arkona** (`json`) : API `/api/v1/releases`, limite 20 pour laisser passer
  les résultats exacts classés après des correspondances partielles.
- **AnkerGames** (`flow`) : API `/api/v1/games` avec `User-Agent`, `Origin` et
  `Referer`. Quand la recherche complète ne renvoie rien (apostrophe droite ou
  courbe selon les titres), le flux relance avec le premier mot
  (`{queryWordUrl}`) et laisse le filtre de pertinence garder le bon jeu.
- **AstralGames** (`flow`) : la recherche est une action serveur Next.js. Le
  flux lit l'identifiant d'action dans la page ou les chunks JavaScript, l'envoie
  en POST (`text/x-component`), lit la réponse en lignes JSON (`1:`) et garde
  l'action en cache. Si le site répond 404 ou sans liste de jeux, l'action est
  oubliée puis relue ; une réponse 200 avec `"games": []` est un résultat vide
  normal.
- **Online-Fix** (`html`) : articles `div.article.clr`, réponse en
  `windows-1251`.
- **scene.cat** (`html`) : lignes `div.release-row`, taille en octets formatée
  (`format: "bytes"`), et message clair si le site affiche une vérification
  Cloudflare.
- **ZeiGames** (`html`) : liens `a[data-linktype="link"]`, limite 20 pour ne pas
  couper les résultats placés en fin de page.

## Contenu du dépôt

```text
.
├── quark-sites.json            # le manifeste, seule donnée lue par Quark
├── README.md                   # ce fichier
├── site/                       # page GitHub Pages (documentation statique)
│   ├── index.html              # page de l'extension, design du site Quark
│   └── assets/                 # icône, polices Archivo (OFL), captures
└── .github/workflows/pages.yml # publication de site/ sur GitHub Pages
```

## Format du manifeste

```json
{
  "schemaVersion": 1,
  "id": "quark-sites",
  "name": "Sites Quark",
  "version": "2.0.0",
  "description": "Huit sites de recherche pour Quark, entièrement décrits par des drivers génériques (json, html et flow).",
  "homepage": "https://github.com/Matheotaku4/Quark",
  "sites": [
    {
      "id": "ankergames",
      "label": "AnkerGames",
      "host": "ankergames.net",
      "searchUrl": "https://ankergames.net/search?q={query}",
      "driver": "flow",
      "steps": [
        {
          "type": "request",
          "url": "https://ankergames.net/api/v1/games?search={queryUrl}&limit=8",
          "headers": { "Accept": "application/json", "User-Agent": "Mozilla/5.0 ..." },
          "save": "response",
          "optional": true
        },
        {
          "type": "extract",
          "input": "response",
          "pattern": "\"data\"\\s*:\\s*\\[\\s*\\]",
          "save": "empty",
          "optional": true
        },
        {
          "type": "if",
          "present": "empty",
          "then": [
            {
              "type": "request",
              "url": "https://ankergames.net/api/v1/games?search={queryWordUrl}&limit=8",
              "headers": { "Accept": "application/json", "User-Agent": "Mozilla/5.0 ..." },
              "save": "response",
              "optional": true
            }
          ]
        }
      ],
      "parse": {
        "source": "response",
        "format": "json",
        "list": "data",
        "title": "title",
        "url": "https://ankergames.net/game/{slug}"
      }
    }
  ]
}
```

| Champ | Obligatoire | Règle |
| --- | --- | --- |
| `schemaVersion` | oui | `1` |
| `id` | oui | `[a-z0-9._-]{1,64}`, unique parmi les extensions installées |
| `name` | oui | 1 à 80 caractères |
| `version` | oui | 1 à 32 caractères |
| `description` | non | texte libre |
| `homepage` | non | URL HTTPS publique |
| `sites` | oui | 1 à 64 sites, identifiants uniques |
| `searchUrl` | oui | HTTPS public, contient `{query}` |

La spécification complète, les exemples de drivers et le guide destiné à un
agent IA sont dans
[`Quark/docs/extensions`](https://github.com/Matheotaku4/Quark/tree/main/docs/extensions).

## Drivers

- **`json`** : pour une API JSON. `list`, `title`, `cover` sont des chemins à
  points ; `{slug}` et les autres accolades reprennent le champ correspondant.
  Driver d'Arkona, de GameBounty et de Kryoto.
- **`html`** : pour une page HTML. Chaque champ accepte `selector`, `attr`,
  `template`, `stripPrefix`, `stripSuffix` et `format` (`bytes` pour une taille
  en octets). Driver d'Online-Fix, de scene.cat et de ZeiGames.
- **`flow`** : pour un site qui demande plusieurs appels. Les étapes
  disponibles sont `request`, `extract` (motif `regex`), `find_urls`,
  `foreach`, `if`, `repeat`, `set`, `unset` et `fail`. La sortie est lue avec
  `parse` (`format: "json"` ou `"html"`, `lines.prefix` pour les réponses en
  lignes JSON). Les variables `{queryUrl}`, `{queryJson}`, `{queryWord}`,
  `{queryWordUrl}` et `{queryWordJson}` sont fournies automatiquement ; `cache`
  garde une variable en mémoire d'une recherche à l'autre. Driver d'AnkerGames
  et d'AstralGames.

Champs communs : `limit` (1 à 20), `dedupe` (true par défaut), `encoding`
(`utf-8` ou `windows-1251`), `blocked` (motifs et message de vérification) et
`relevance` (`mode: all | any | off`, `aliases`).

En-têtes autorisés dans `request.headers` : `Accept`, `Accept-Language`,
`Cache-Control`, `Content-Type`, `Next-Action`, `Origin`, `Pragma`, `Referer`,
`Sec-CH-UA`, `Sec-CH-UA-Mobile`, `Sec-CH-UA-Platform`, `Sec-Fetch-Dest`,
`Sec-Fetch-Mode`, `Sec-Fetch-Site`, `User-Agent`, `X-Requested-With`.

Un manifeste est rejeté en entier si un seul site est invalide.

Un flux ne peut pas exécuter le JavaScript d'un site. Les sites dont la
recherche s'exécute entièrement dans le navigateur, sans API ni résultats
rendus côté serveur, ne peuvent pas être ajoutés avec ces drivers.

## Sécurité et limites

- HTTPS obligatoire, hôte public uniquement (`localhost`, adresses privées et
  `127.0.0.1` interdits).
- Aucun cookie, aucun `Authorization`, aucun code exécuté.
- 256 Kio maximum, 64 sites maximum, 20 résultats par site au maximum (8 pour la
  plupart ici, 12 pour AstralGames, 20 pour Arkona et ZeiGames).
- Un flux compte au plus 64 étapes, 6 niveaux d'imbrication et 8 variables en
  cache ; les motifs `regex` font 512 caractères au plus.
- Chaque redirection est revalidée (HTTPS public uniquement).
- Le réseau n'est utilisé que pour charger un manifeste absent du cache et lors
  d'une recherche demandée.
- Aucun code exécutable dans le dépôt : ni JavaScript, ni script shell, ni
  hook d'installation. Les polices et les captures de `site/assets/` sont des
  fichiers statiques destinés à la documentation ; Quark ne charge jamais la
  page GitHub Pages.

## Dépannage

| Symptôme | Cause probable |
| --- | --- |
| `HTTP 404` | mauvaise branche, fichier renommé ou dépôt privé |
| `manifeste illisible` | JSON invalide, ou manifeste 2.0.0 lu par Quark 3.4.x |
| `HTTPS obligatoire` | adresse en `http://` |
| `hôte local ou privé interdit` | `localhost`, `127.0.0.1`, `192.168.x.x` |
| `site en double` | deux sites avec le même `id` |
| `driver inconnu` | nom de driver absent de `json`, `html` ou `flow` |
| aucun résultat | extension absente de **Réglages → Extensions**, ou cache vide |

## Page GitHub Pages

La page de l'extension est publiée depuis `site/` par
`.github/workflows/pages.yml` :

- **Page :** <https://matheotaku4.github.io/Quark-sites-extension/>
- **Site de Quark :** <https://matheotaku4.github.io/Quark/>

Elle reprend l'en-tête, le nouveau design sombre, les boutons et le pied de
page du site de Quark. Le logo **Quark** renvoie au site principal et l'onglet
**Extension** est actif. Le site de Quark pointe vers cette page depuis sa
navigation (`Extension`) et son pied de page.

GitHub Pages doit être activé avec la source **GitHub Actions** dans les
réglages du dépôt (`Settings → Pages → Build and deployment → Source`).

## Licence

Le manifeste et ce dépôt sont sous licence **MIT** (voir [`LICENSE`](LICENSE)).
Les polices Archivo de `site/assets/` sont distribuées sous SIL Open Font
License (voir [`site/assets/OFL.txt`](site/assets/OFL.txt)).
