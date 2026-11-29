# bam

Ma pipeline de référence. Tout projet s'aligne dessus. Un agent IA qui met en place une CI/CD dans un de mes
projets part d'ici et reproduit ce document à l'identique.

## Le principe

- **CI = `dev`.** On vérifie le code (lint, tests) avant la fusion, puis on construit les images **une seule fois**.
- **CD = `staging` puis `main`.** On ne construit plus rien : on déploie les images déjà construites, on vérifie
  qu'elles tournent, puis on les marque.
- Ce qui part en production est donc, au bit près, ce qui a été validé en recette.

```mermaid
flowchart LR
  E["feature/* · fix/* · …"] -- "PR : lint + tests" --> D["dev<br>CI : build"]
  D -- PR --> S["staging<br>CD : recette"]
  S -- "PR + feu vert" --> M["main<br>CD : production"]
```

## Les branches

| Branche | Rôle | Reçoit seulement | Fusion |
|---|---|---|---|
| `dev` | intégration (CI) | des branches enfants | squash |
| `staging` | recette (CD) | `dev` | merge commit |
| `main` | production (CD) | `staging` | merge commit |

Branches enfants, créées depuis `dev`, supprimées après fusion : `feature/…`, `fix/…`, `refactor/…`, `test/…`,
`docs/…`, `ci/…`, `chore/…`, et `dependabot/…`.

Aucun push direct sur les trois branches. Les promotions se font en merge commit : un squash créerait sur la
cible un commit absent de la source, et la promotion suivante serait refusée.

## CI : jusqu'à `dev`

**Sur la PR vers `dev`**, contrôles obligatoires avant fusion :

1. la branche source a un préfixe autorisé ;
2. lint et tests des **services impactés**, c'est-à-dire ceux dont une source déclarée a changé (un dossier
   partagé impacte tous les services qui le déclarent, un changement de CI les impacte tous).

**À la fusion dans `dev`** :

1. chaque service a une **empreinte**, un hash de ses sources et de sa configuration de build ;
2. on construit seulement les services dont l'empreinte n'a pas encore d'image, taguée `c-<empreinte>` ;
3. on publie le **manifeste** du commit, qui donne pour chaque service l'image et son digest exact, et on pose
   le tag `dev`.

À ce stade, l'image est **non promue** : construite, mais validée nulle part.

## CD : `staging` puis `main`

Le même workflow sert pour les deux environnements, une promotion à la fois par environnement (les suivantes
attendent, sans annuler celle en cours).

| Étape | Ce qui se passe | Si ça échoue |
|---|---|---|
| 1. Contrôle de la PR | `staging` ne reçoit que `dev`, `main` que `staging` ; la cible ne contient rien d'absent de la source. Vers `main` : le code proposé porte le tag `staging`. | PR refusée |
| 2. Sélection | On recalcule l'empreinte de chaque service : même code, donc **l'image exacte** construite par la CI, jamais « la dernière ». Si son build est en cours, on attend 20 minutes au plus. | Échec, **jamais de reconstruction** |
| 3. Déploiement | Par digest (`image@sha256:…`) à partir du manifeste, pas par tag. | Retour arrière |
| 4. Vérification | Chaque service répond sur sa route de santé, avec le commit attendu, dans les 10 minutes. | Retour arrière |
| 5. Tests de recette (`staging` seulement) | Tests de bout en bout contre l'environnement, ou au minimum un parcours critique. | Retour arrière |
| 6. Tag | `staging` ou `prod` sur les images et le manifeste : il dit ce qui tourne vraiment. | — |

**Retour arrière automatique** : on redéploie le manifeste qui portait le tag avant la promotion, le tag ne bouge
pas, le job est rouge et une alerte part.

**Feu vert vers `main`** : on n'ouvre la PR `staging` → `main` que si la dernière promotion en recette est verte
et que le changement a été essayé à la main quand aucun test ne le couvre. C'est une décision humaine, prise
dans la PR.

**Version** : un tag Git `vX.Y.Z` posé sur `main` ajoute le tag `vX.Y.Z` aux images et crée la release GitHub,
avec le manifeste joint.

## Les tags

| Tag | Posé | Bouge ? |
|---|---|---|
| `c-<empreinte>` | au build | jamais |
| `dev` | à la fusion dans `dev` | oui |
| `staging` / `prod` | après un déploiement vérifié | oui |
| `vX.Y.Z` | à la pose d'une version | jamais |

**Jamais de `latest`.** Les images **non promues** (sans `dev`, `staging`, `prod` ni version) sont supprimées
au-delà de 14 jours par un nettoyage hebdomadaire. Le premier lancement se fait en essai, il liste sans supprimer.

## Correctif urgent et retour arrière

- **Un correctif ne va jamais directement en production.** Il suit le même chemin, `fix/…` → `dev` → `staging`
  → `main`, avec tous les tests. On enchaîne les marches sans attendre : c'est la seule différence.
- Conséquence : **`dev` doit pouvoir partir en production à tout moment.** Une fonctionnalité pas finie reste
  sur sa branche ou est fusionnée désactivée.
- **Retour arrière manuel** : un workflow `workflow_dispatch` redéploie une version précédente (`vX.Y.Z`) et
  remet `prod` dessus, sans reconstruire. Les migrations de base restent compatibles avec la version précédente,
  sinon le retour arrière casse.

## Ce qu'un projet doit avoir

- [ ] Branches `dev`, `staging`, `main`, et rulesets : PR et contrôles obligatoires, modes de fusion ci-dessus,
      branches fusionnées supprimées.
- [ ] `.github/images/services.json` : image, Dockerfile et sources de chaque service.
- [ ] `.github/dependabot.yml` avec `target-branch: dev`.
- [ ] Workflows : contrôle de PR (source et lint/tests), build sur `dev`, promotion sur `staging` et `main`,
      version, retour arrière, nettoyage.
- [ ] Une route de santé par service, qui renvoie le commit exécuté.
- [ ] Ni `latest`, ni secret, ni URL interne dans le dépôt.
- [ ] Tout écart à ce document noté dans le README du projet. Exemple : un environnement qui suit un tag
      (Watchtower) se déploie en posant le tag, donc avant la vérification ; en cas d'échec, on remet le tag
      sur l'ancien manifeste.

## Pour un agent IA

1. Lis ce document en entier ; il fait foi. L'implémentation de `abnd-corp/gouvernance` (`scripts/images.sh`)
   peut servir d'exemple, mais elle est incomplète (voir plus bas).
2. Compare le projet à la liste ci-dessus : ce qui existe, ce qui manque, ce qui s'écarte.
3. Reproduis la méthode sans l'adapter. Si un point est discutable ou impossible, signale-le au lieu de le changer.
4. Ne copie aucun secret, jeton ni URL interne.
5. Termine par un résumé : ajouts, modifications, écarts restants, gestes manuels (rulesets, droits GHCR, secrets).

## Où en sont les projets

État au 29/11/2026.

| Projet | État |
|---|---|
| `abnd-corp/gouvernance` | Le contrôle de branche source est en place, mais il n'accepte vers `dev` que `feature/*` et `dependabot/*`. La partie images (empreinte, manifeste, tags, nettoyage) n'existe que dans la PR #57, **pas fusionnée**. Nulle part : déploiement par digest, vérification, tests de recette, feu vert, retour arrière. |
| Dépôts de `abnd-corp` | Les 16 dépôts de projet ont les trois branches et le contrôle de source. **Aucun** n'a la CI/CD d'images. Abatelier construit encore à la fusion dans `main`, l'inverse de cette méthode. |
| `duck` | Build sur `dev` et sélection par empreinte du code déjà bons. Manquent : `latest` à retirer, manifeste, build des seuls services impactés, nettoyage, vérification, retour arrière. |
| `traintracks` | Origine du modèle, avec ses propres workflows, à aligner. |
