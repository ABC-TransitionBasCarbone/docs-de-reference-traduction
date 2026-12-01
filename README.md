# docs-de-reference-traduction — Références de traduction FR → EN

Repo centralisant les éléments de traduction utilisés par les différents documents et
applicatifs internes et externes de l'ABC (méthode Bilan Carbone®, coût de l'inaction, etc.).

## Contenu

| Fichier | Rôle |
|---|---|
| `Glossaire - V*.xlsx` | Glossaire officiel FR → EN, **un onglet par document à traduire** (repli : onglet « Glossaire »). Colonnes : `Title` (FR), `Translated title` (EN), `Definition`, etc. Le nom est horodaté : uploader la nouvelle version à la racine, le pipeline prend la plus récente. |
| `liens-en.csv` | Liens externes FR → EN (colonnes `fr;en;identique ?;commentaire;pages`, format Excel FR : point-virgule, BOM UTF-8). Plusieurs documents → préférer `liens/<slug>.csv`. |
| `images-en.json` | Correspondance image FR → image EN : `"nom du fichier FR dans .gitbook/assets"` → `"nom EN"`. Plusieurs documents → préférer `images/<slug>.json`. |

Édition : directement sur GitHub pour les CSV/JSON (bouton crayon) ; pour le classeur,
télécharger → modifier dans Excel → réuploader (les onglets « Suivi … » servent au suivi
interne, ne pas les supprimer).

## Consommation par les pipelines de traduction

- **Workflows GitHub Actions** des repos de chaque guide : checkout de ce repo dans
  `references/` (repo public : `${{ github.token }}` suffit en lecture), puis
  `scripts/translate.py` lancé avec `REFS_DIR=references` et `DOC=<slug du repo>`.
- **En local (agent ou humain)** :
  `git clone https://github.com/ABC-TransitionBasCarbone/docs-de-reference-traduction.git`,
  puis depuis le repo du guide :
  `REFS_DIR=<chemin du clone> DOC=<slug> python scripts/translate.py …`

## Propagation d'une modification des tables

Le workflow [dispatch-reapply.yml](.github/workflows/dispatch-reapply.yml) envoie, à chaque
push modifiant une table, un `repository_dispatch` (`reapply-references`) aux repos
consommateurs listés dans sa variable `REPOS` : chacun réapplique alors les tables à toutes
ses pages EN. Il faut pour cela un PAT en secret `DISPATCH_PAT` de ce repo (fine-grained,
« Actions: read & write » sur chaque repo consommateur). Sans ce secret, relancer
manuellement le workflow « Translate FR to EN » du repo concerné avec « réappliquer » coché.

---

## Contenu

| Fichier | Rôle | Édition |
|---|---|---|
| `Glossaire - V*.xlsx` | Glossaire officiel FR → EN, **un seul onglet « Glossaire » partagé** (si besoin, une colonne « repo » indiquera l'origine d'un terme). Colonnes : `Title` (FR), `Translated title` (EN), `Definition`… Le nom est horodaté : uploader la nouvelle version à la racine, le pipeline prend la plus récente. | Excel → upload (les onglets « Suivi … » servent au suivi interne, ne pas les supprimer) |
| `liens/<slug>.md` | Liens externes FR → EN du document `<slug>`, en **tableau markdown** (colonnes `fr`, `en`, `commentaire`, `pages`). Un lien FR terminé par `*` est un préfixe. | Directement sur GitHub (bouton crayon, rendu tableau) |
| `images/<slug>.md` | Correspondance image FR → image EN du document `<slug>`, en tableau markdown (colonnes `image FR (.gitbook/assets)`, `image EN`). | Directement sur GitHub |

Anciens formats encore lus en repli pendant la transition : `liens-en.csv` / `liens-en.md`
et `images-en.json` / `images-en.md` à la racine.

## Consommation par les pipelines de traduction

- **Workflows GitHub Actions** des repos de chaque guide : checkout de ce repo dans
  `references/` (repo public : `${{ github.token }}` suffit en lecture), puis
  `scripts/translate.py` lancé avec `REFS_DIR=references` et `DOC=<slug du repo>`.
- **En local (agent ou humain)** :
  `git clone https://github.com/ABC-TransitionBasCarbone/docs-de-reference-traduction.git`,
  puis depuis le repo du guide :
  `REFS_DIR=<chemin du clone> DOC=<slug> python scripts/translate.py …`

## Propagation d'une modification des tables

Le workflow [dispatch-reapply.yml](.github/workflows/dispatch-reapply.yml) envoie, à chaque
push modifiant une table, un `repository_dispatch` (`reapply-references`) aux repos
consommateurs listés dans sa variable `REPOS` : chacun réapplique alors les tables à toutes
ses pages EN. Il faut pour cela un PAT en secret `DISPATCH_PAT` de ce repo (fine-grained,
« Actions: read & write » sur chaque repo consommateur). Sans ce secret, relancer
manuellement le workflow « Translate FR to EN » du repo concerné avec « réappliquer » coché.
