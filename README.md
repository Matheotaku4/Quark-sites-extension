# Sites Quark — extension de recherche pour Quark

**Extension officielle de [Quark](https://github.com/Matheotaku4/Quark).** Un
seul fichier JSON, sans code exécutable, qui réactive la recherche sur les sept
sites fournis avec Quark et ajoute **Arkona** via le driver `json` :
GameBounty, AnkerGames, AstralGames, Kryoto, Online-Fix, scene.cat, Arkona et
ZeiGames.

<p>
  <a href="https://matheotaku4.github.io/Quark/">Site de Quark</a> ·
  <a href="https://github.com/Matheotaku4/Quark/wiki">Documentation</a> ·
  <a href="https://github.com/Matheotaku4/Quark/releases">Télécharger Quark</a> ·
  <a href="https://matheotaku4.github.io/Quark/extension/">Page de l'extension</a>
</p>

`MIT` · `schemaVersion 1` · `8 sites` · `0 code exécuté`

---

## Pourquoi cette extension ?

Depuis Quark 2.1, la recherche de sites est **désactivée par défaut** : Quark ne
contacte aucun site de téléchargement tant qu'aucune extension n'est installée.
Ce dépôt fournit le manifeste qui réactive les sept adaptateurs historiques et
ajoute Arkona avec le driver générique `json`.
Quark ne lit que du JSON ; la page GitHub Pages de ce dépôt n'est qu'une
documentation et n'est jamais chargée par l'application.

Sans URL configurée dans `settings.extension_sources`, aucune recherche n'est
envoyée et aucune requête réseau n'est faite.

## Installation en 30 secondes

1. Copie l'URL brute du manifeste :

   ```text
   https://raw.githubusercontent.com/Matheotaku4/Quark-sites-extension/main/quark-sites.json
   ```

2. Ouvre `~/.config/quark/config.json` et ajoute cette URL au tableau
   `settings.extension_sources` :

   ```json
   {
     "settings": {
       "extension_sources": [
         "https://raw.githubusercontent.com/Matheotaku4/Quark-sites-extension/main/quark-sites.json"
       ]
     }
   }
   ```

3. Redémarre Quark. Ouvre une fiche de jeu puis le bouton des sites de
   téléchargement : les résultats sont groupés sous GameBounty, AnkerGames,
   AstralGames, Kryoto, Online-Fix, scene.cat, Arkona et ZeiGames.

Quark met le manifeste en cache dans `~/.config/quark/extensions.json`. Pour
forcer une relecture, supprime ce fichier puis redémarre Quark. Pour désactiver
l'extension, retire l'URL de `settings.extension_sources` et redémarre.

## Les huit sites

| Identifiant | Site | Hôte | Driver |
| --- | --- | --- | --- |
| `gamebounty` | GameBounty | `gamebounty.st` | `gamebounty` |
| `ankergames` | AnkerGames | `ankergames.net` | `ankergames` |
| `astralgames` | AstralGames | `astralgames.net` | `astralgames` |
| `kryoto` | Kryoto | `kryo.to` | `kryoto` |
| `onlinefix` | Online-Fix | `online-fix.me` | `onlinefix` |
| `scenecat` | scene.cat | `scene.cat` | `scenecat` |
| `arkona` | Arkona | `arkona.dev` | `json` |
| `zeigames` | ZeiGames | `zeigames.com` | `zeigames` |

Les identifiants des sept adaptateurs intégrés sont imposés par Quark : ne les
renomme pas. `arkona` utilise le driver générique `json` et peut être modifié
sans toucher au code de Quark.

### Arkona

Arkona expose une API JSON publique. L'entrée interroge
`https://arkona.dev/api/v1/releases?q={query}&limit=20`, lit le tableau
`releases`, affiche `name` comme titre, `source` et `group` comme détail, et
ouvre `https://arkona.dev/release/{name}`. La limite est fixée à 20 pour laisser
passer les résultats exacts que la recherche du site classe parfois après des
correspondances partielles.

## Contenu du dépôt

```text
.
├── quark-sites.json            # le manifeste, seule donnée lue par Quark
├── README.md                   # ce fichier
├── site/                       # redirection vers le sous-site Quark
│   ├── index.html              # redirige vers /Quark/extension/
│   └── assets/                 # icône, polices Archivo (OFL), captures
└── .github/workflows/pages.yml # publication de site/ sur GitHub Pages
```

## Format du manifeste

```json
{
  "schemaVersion": 1,
  "id": "quark-sites",
  "name": "Sites Quark",
  "version": "1.1.0",
  "description": "Huit sites de recherche pour Quark : les sept adaptateurs d'origine et Arkona.",
  "homepage": "https://github.com/Matheotaku4/Quark",
  "sites": [
    {
      "id": "gamebounty",
      "label": "GameBounty",
      "host": "gamebounty.st",
      "searchUrl": "https://gamebounty.st/search?q={query}",
      "driver": "gamebounty"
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

- **Intégrés** : `gamebounty`, `ankergames`, `astralgames`, `kryoto`,
  `onlinefix`, `zeigames`, `scenecat`. Aucune configuration supplémentaire ;
  ils réutilisent les adaptateurs écrits dans Quark.
- **`json`** : pour une API JSON. Les champs `list`, `title`, `cover` sont des
  chemins à points ; `{slug}` et les autres accolades reprennent le champ
  correspondant.
- **`html`** : pour une page HTML. Chaque champ accepte `selector`, `attr`,
  `template`, `stripPrefix` et `stripSuffix`. Les URL relatives sont résolues
  par rapport à l'adresse de la requête.

En-têtes autorisés dans `request.headers` : `Accept`, `Accept-Language`,
`Content-Type`, `User-Agent`, `Referer`, `Origin`, `Next-Action`,
`X-Requested-With`.

## Ajouter un site

Si le site n'est pas l'un des sept intégrés, utilise le driver `json` ou `html`
et conserve les entrées existantes. Exemple de driver HTML :

```json
{
  "id": "example",
  "label": "Example",
  "host": "example.com",
  "searchUrl": "https://example.com/search?q={query}",
  "driver": "html",
  "request": { "method": "GET", "url": "https://example.com/search?q={query}" },
  "items": "div.result",
  "title": { "selector": "h2" },
  "url": { "selector": "a", "attr": "href" },
  "detail": [{ "selector": ".size" }],
  "cover": { "selector": "img", "attr": "src" },
  "limit": 8
}
```

Un manifeste est rejeté en entier si un seul site est invalide.

Les sites dont la recherche s'exécute entièrement dans le navigateur, sans API
JSON ni résultats rendus côté serveur, ne peuvent pas être ajoutés avec ces deux
drivers : un manifeste data-only ne peut pas exécuter leur JavaScript. Il faut
alors un driver dédié dans Quark.

## Sécurité et limites

- HTTPS obligatoire, hôte public uniquement (`localhost`, adresses privées et
  `127.0.0.1` interdits).
- Aucun cookie, aucun `Authorization`, aucun code exécuté.
- 256 Kio maximum, 64 sites maximum, 8 résultats par site par défaut (20 pour
  Arkona).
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
| `manifeste illisible` | JSON invalide |
| `HTTPS obligatoire` | adresse en `http://` |
| `hôte local ou privé interdit` | `localhost`, `127.0.0.1`, `192.168.x.x` |
| `site en double` | deux sites avec le même `id` |
| `driver inconnu` | nom de driver absent de la liste |
| aucun résultat | URL absente de `settings.extension_sources`, ou cache vide |

## Page GitHub Pages

La page de l'extension vit maintenant dans le site de Quark, publié depuis
`site/` du dépôt Quark :

- **Page :** <https://matheotaku4.github.io/Quark/extension/>
- **Site de Quark :** <https://matheotaku4.github.io/Quark/>

Elle reprend l'en-tête, les tokens AMOLED, les boutons et le pied de page du
site de Quark. Le logo **Quark** renvoie au site principal et l'onglet
**Extension** est actif. Le site de Quark pointe vers cette page depuis sa
navigation (`Extension`) et son pied de page.

Ce dépôt garde le manifeste et redirige son ancienne URL
<https://matheotaku4.github.io/Quark-sites-extension/> vers le sous-site
(`site/index.html`, publié par `.github/workflows/pages.yml`).

GitHub Pages doit être activé avec la source **GitHub Actions** dans les
réglages du dépôt (`Settings → Pages → Build and deployment → Source`).

## Licence

Le manifeste et ce dépôt sont sous licence **MIT** (voir [`LICENSE`](LICENSE)).
Les polices Archivo de `site/assets/` sont distribuées sous SIL Open Font
License (voir [`site/assets/OFL.txt`](site/assets/OFL.txt)).
