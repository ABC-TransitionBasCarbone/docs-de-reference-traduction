# docs-de-reference-traduction — Références de traduction FR → EN

Repo centralisant les éléments de traduction utilisés par les différents documents et
applicatifs internes et externes de l'ABC (méthode Bilan Carbone®, coût de l'inaction, etc.).

## Contenu

| Fichier | Rôle | Édition |
|---|---|---|
| `Glossaire - V*.xlsx` | Glossaire officiel FR → EN, avec un seul onglet. Si besoin, on ajoutera une colonne permettant d'indiquer de quelle méthode provient un terme spécifique. Le nom est du fichier est horodaté : Pour le modifier, il faut télécharger la dernière version, la modifié, la dater, et la réuploader. Idéalement, supprimer les anciennes version, même si les pipelines cherchent la dernière en date.
| `liens/<slug>.md` | Liens externes (non internes au document Gitbook), donnant les correspondances entre le lien FR et le lien EN pour la traduction, en **tableau markdown** (colonnes `fr`, `en`, `Statut`, `pages`). Un fichier par fichier Gitbook (donc par repo). Détail dans les fichiers en question.
| `images/<slug>.md` | Correspondance entre les images FR et les images EN du document, en tableau markdown (colonnes `image FR (.gitbook/assets)`, `image EN`). Un fichier par fichier Gitbook (donc par repo). Détail dans les fichiers en question.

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
