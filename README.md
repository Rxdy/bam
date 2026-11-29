# bam

Mon mémo de pipeline : comment le code va d'une branche de travail jusqu'à la production.

C'est la **référence**. Un projet qui livre autrement s'aligne sur ce document. Un agent IA qui met en place
ou corrige la CI/CD d'un de mes projets part d'ici (voir [Pour un agent IA](#pour-un-agent-ia)).

Ce dépôt décrit la méthode, il ne contient pas de code à appeler. L'implémentation la plus avancée de la partie
images est dans [`abnd-corp/gouvernance`](https://github.com/abnd-corp/gouvernance), mais seulement dans une PR
pas encore fusionnée (voir [Où en sont les projets](#où-en-sont-les-projets)). `gouvernance` couvre tout le
fonctionnement de l'organisation (charte, PR, issues) ; `bam` ne parle que de la pipeline, et c'est `bam` qui fait
foi sur ce sujet.

## En une phrase

**On construit une seule fois, à la fusion dans `dev`, puis on promeut la même image jusqu'à la production,
sans jamais la reconstruire.** Ce qui a été validé en recette est donc, au bit près, ce qui part en production.

## Les trois branches

| Branche | Environnement | Ne reçoit que | Mode de fusion |
|---|---|---|---|
| `dev` | développement | des branches enfants | squash |
| `staging` | recette (test) | `dev` | merge commit |
| `main` | production | `staging` | merge commit |

**Branches enfants**, toujours créées depuis `dev` et supprimées après fusion :

| Préfixe | Pour |
|---|---|
| `feature/<fonctionnalité>` | une fonctionnalité |
| `fix/<erreur>` | une correction, hotfix compris |
| `refactor/…`, `test/…`, `docs/…`, `ci/…`, `chore/…` | le reste |
| `dependabot/…` | les montées de dépendances ouvertes par Dependabot |

Rien d'autre n'est accepté : pas de push direct sur les trois branches, pas de PR d'une branche enfant vers
`staging` ou `main`, pas de PR de `dev` vers `main`.

**Pourquoi un merge commit pour les promotions.** Le contrôle de promotion vérifie que la cible ne contient
aucun commit absent de la source, en ignorant les merge commits des promotions précédentes. Un squash créerait
sur `staging` un commit ordinaire qui n'existe pas dans `dev` : à la promotion suivante, `staging` aurait l'air
« en avance » sur `dev`, et le contrôle échouerait.

**Dependabot** ouvre ses PR vers la branche par défaut : il faut lui indiquer `target-branch: dev` dans
`.github/dependabot.yml`, sinon ses PR visent `main` et sont refusées.

## Le parcours

```mermaid
flowchart LR
  E["feature/* · fix/* · …"] -- "PR : lint + tests<br>des services impactés" --> D[dev]
  D -- "build une seule fois" --> R[("registre<br>GHCR")]
  D -- PR --> S[staging]
  S -- "déploiement recette<br>puis tag staging" --> R
  S -- PR --> M[main]
  M -- "déploiement production<br>puis tag prod" --> R
```

### 1. PR vers `dev` : on vérifie avant de fusionner

- La CI tourne **sur la PR**, pas après la fusion : contrôle de la branche source, puis lint et tests des
  services impactés.
- Un service est **impacté** quand une de ses sources (déclarées dans `services.json`, voir plus bas) diffère
  entre `dev` et la PR. Un dossier partagé déclaré dans plusieurs services les rend tous impactés. Un changement
  de la CI ou de `services.json` impacte tous les services.
- Ces contrôles sont **obligatoires** : la fusion est bloquée tant qu'ils ne sont pas verts.

### 2. Fusion dans `dev` : on construit, une seule fois

- Chaque service a une **empreinte** : un hash de ses sources, de sa configuration de build et des plateformes
  visées. Son image porte le tag `c-<empreinte>`.
- On ne construit que les services dont l'empreinte n'a pas encore d'image. Un service inchangé réutilise
  son image existante.
- On publie le **manifeste** du commit (voir plus bas) et on pose le tag `dev`.
- Une image qui ne porte que `c-…` est **non promue** : personne ne l'a encore validée.
- Si le projet a un environnement de développement déployé, il est déployé et vérifié comme la recette
  (étapes 4 et 5 ci-dessous).

### 3. Fusion dans `staging` : on promeut, on déploie, on vérifie, on tague

1. **Contrôle de la PR** : la source est `dev`, et `staging` ne contient aucun commit absent de `dev`.
2. **Sélection** : pour chaque service, on recalcule l'empreinte du code fusionné. Comme `staging` ne reçoit
   que `dev`, c'est le même code, donc la même empreinte, donc **l'image exacte qui a été construite**. On ne
   prend jamais « la dernière image » : si deux fusions dans `dev` se suivent, la dernière n'est pas forcément
   le code qu'on promeut.
3. **Image absente** : si le build de `dev` est encore en cours, on attend, avec une limite (20 minutes). Au-delà,
   ou si le build a échoué, la promotion **échoue**. On ne reconstruit jamais ici.
4. **Déploiement** de ces images sur la recette, par digest (voir [Déployer et vérifier](#déployer-et-vérifier)).
5. **Vérification** que la recette tourne bien la version attendue.
6. **Tests de recette** contre l'environnement déployé : tests de bout en bout s'il y en a, sinon un parcours
   minimal (la page d'accueil répond, on se connecte, l'action principale marche).
7. **Tag `staging`** sur les images et sur le manifeste : c'est la trace de ce qui est validé en recette.

**Une seule promotion à la fois par environnement** : une promotion qui arrive pendant qu'une autre tourne
attend la fin de la première, sans l'annuler (`concurrency` avec `cancel-in-progress: false`).

### Le feu vert de la recette

On n'ouvre la PR `staging` → `main` que si :

- la dernière promotion de `staging` est verte (déploiement, vérification, tests de recette) ;
- ce qui a changé a été essayé à la main en recette, quand un test automatique ne le couvre pas.

La PR vers `main` vérifie le premier point toute seule : le manifeste `staging` doit être celui du code proposé.
Le second point est une décision humaine, prise dans la PR.

### 4. Fusion dans `main` : même chose, avec l'image de recette

Même enchaînement, avec trois différences :

- la source doit être `staging`, et `main` ne contient aucun commit absent de `staging` ;
- le code proposé doit porter le tag `staging` : sinon, il n'a pas été validé en recette et la PR est refusée ;
- le code de `main` est celui de `staging`, donc les empreintes retrouvent **les images promues en recette**,
  et pas une image non promue. C'est tout l'intérêt de la méthode.

Le tag posé est `prod`.

**Poser une version.** Un tag Git `vX.Y.Z` posé sur `main` (donc sur ce qui est en production) ajoute le tag
`vX.Y.Z` aux images et au manifeste, et crée la release GitHub avec le manifeste joint. Un tag qui n'est pas
sur `main` est refusé.

## Les tags

| Tag | Posé | Bouge ensuite ? | Rôle |
|---|---|---|---|
| `c-<empreinte>` | au build | jamais | identité de l'image |
| `dev` | à la fusion dans `dev` | oui | dernière image construite |
| `staging` | après une recette vérifiée | oui | ce qui tourne en recette |
| `prod` | après une production vérifiée | oui | ce qui tourne en production |
| `vX.Y.Z` | à la pose d'une version | jamais | point de retour arrière |

**Jamais de `latest`**, même pour un outil de mise à jour automatique : on ne sait pas ce qu'il désigne. Un tel
outil suit `prod`.

## Le manifeste

Pour un commit, le manifeste liste chaque service avec son image, son empreinte et son **digest** exact :

```json
{
  "projet": "mon-projet",
  "depot": "Rxdy/mon-projet",
  "commit": "8bea9c5…",
  "services": {
    "api": { "image": "ghcr.io/rxdy/mon-projet-api", "empreinte": "c-1a2b…", "digest": "sha256:…",
             "ref": "ghcr.io/rxdy/mon-projet-api@sha256:…" }
  }
}
```

Il est publié sur GHCR (`<projet>-manifeste:<commit>`) et reçoit les mêmes tags d'étape que les images.
Il n'y a pas de date dedans : pour un même commit, il reste identique d'une étape à l'autre. Il répond à la
question « qu'est-ce qui tourne en production ? », et c'est lui qu'on redéploie pour un retour arrière.

## Déployer et vérifier

**Déployer par digest.** La CD déploie les `ref` du manifeste (`image@sha256:…`), pas un tag : ce qui est
déployé ne peut pas changer entre la sélection et le déploiement. Le tag d'étape est posé **après** la
vérification, et dit donc toujours ce qui tourne vraiment.

**Vérifier.** Chaque service expose une route de santé qui renvoie son état et le commit qu'il exécute
(`/sante`, par exemple). Après le déploiement, la CD interroge l'environnement jusqu'à ce que chaque service
réponde « en bonne santé » **avec le commit attendu**, avec une limite (10 minutes).

**Si la vérification échoue** :

1. la CD redéploie le manifeste qui portait le tag d'étape avant elle (retour arrière automatique) ;
2. le tag d'étape ne bouge pas ;
3. le job est rouge, et une notification part (mail ou autre canal du projet).

**Cas d'un environnement qui suit un tag** (Watchtower sur le Pi, par exemple). Là, poser le tag *est* le
déploiement, donc on ne peut pas déployer avant de taguer. On note d'abord le manifeste qui portait le tag,
on pose le tag, on vérifie, et en cas d'échec on remet le tag sur l'ancien manifeste. C'est un écart toléré :
à noter dans le README du projet.

## Retour arrière

- **On ne reconstruit pas, on ne revert pas le code dans l'urgence** : on redéploie le manifeste d'une version
  précédente (`vX.Y.Z` ou un commit) et on remet le tag `prod` dessus.
- Un workflow manuel « Retour arrière » (`workflow_dispatch`) prend l'environnement et la version en entrée, et
  fait déploiement, vérification et tag comme une promotion.
- La correction suit ensuite le chemin normal, par une branche `fix/…`.
- Un retour arrière d'image ne défait pas une migration de base de données. Les migrations doivent donc
  rester compatibles avec la version précédente : on ajoute d'abord (colonne, table), on retire seulement dans
  une version suivante.

## Hotfix

**Pas d'exception au chemin, et pas d'exception aux tests.** Un correctif urgent suit exactement le même
parcours qu'une fonctionnalité, simplement sans attendre entre les marches :

1. `fix/<erreur>` depuis `dev` ; la PR passe le lint et les tests ; fusion dans `dev`, build.
2. PR `dev` → `staging` : déploiement, vérification, tests de recette, et on essaie le correctif à la main.
3. Feu vert de la recette, puis PR `staging` → `main`.

Ce qui va plus vite, c'est qu'on enchaîne les marches au lieu d'attendre la prochaine livraison. Rien n'est
sauté. Une correction poussée ailleurs n'aurait pas d'image construite, et la promotion la refuserait : c'est
voulu.

Il en découle une règle : **`dev` doit pouvoir partir en production à tout moment.** Une fonctionnalité pas
finie reste sur sa branche, ou est fusionnée désactivée (option de configuration). Sinon, un hotfix
embarquerait avec lui du travail qui n'est pas prêt.

## Nettoyage

- Les images **non promues** (ni `dev`, ni `staging`, ni `prod`, ni `vX.Y.Z`) sont supprimées au-delà de
  **14 jours**, par un workflow hebdomadaire.
- Les images promues et les versions ne sont jamais supprimées automatiquement.
- Une image multi-architecture référence des manifestes sans tag : ceux des images gardées sont protégés.
- Le premier lancement se fait en essai : il liste sans supprimer.

## Ce qu'un projet doit avoir

- [ ] Les branches `dev`, `staging` et `main`.
- [ ] Le contrôle « branche source autorisée » sur les PR vers les trois branches, avec la vérification que la
      cible ne contient rien d'absent de la source.
- [ ] Les règles de branche (rulesets) : PR obligatoire, contrôles obligatoires, modes de fusion du tableau,
      suppression des branches fusionnées. Sur un dépôt privé du plan gratuit, les rulesets n'existent pas :
      la règle repose alors sur la discipline, et l'écart est noté.
- [ ] `.github/images/services.json` : pour chaque service, son image, son Dockerfile et ses sources.
- [ ] La CI de PR : lint et tests des services impactés.
- [ ] Le build à la fusion dans `dev` (empreinte, image `c-…`, manifeste, tag `dev`).
- [ ] `.github/dependabot.yml` avec `target-branch: dev`.
- [ ] La promotion à la fusion dans `staging` et `main` : sélection par empreinte, déploiement par digest,
      vérification, tests de recette (sur `staging`), tag, une seule promotion à la fois.
- [ ] Le contrôle sur la PR vers `main` : le code proposé porte le tag `staging`.
- [ ] La pose de version `vX.Y.Z` avec release et manifeste.
- [ ] Le workflow manuel de retour arrière.
- [ ] Le nettoyage hebdomadaire des images non promues.
- [ ] Une route de santé dans chaque service, qui renvoie son commit.
- [ ] Ni tag `latest`, ni secret, ni URL interne dans le dépôt.
- [ ] Les écarts à ce document, notés dans le README du projet.

## Pour un agent IA

Si on t'a demandé d'appliquer cette pipeline à un projet :

1. Lis ce README en entier. En cas de doute sur la façon de faire, regarde l'implémentation dans
   `abnd-corp/gouvernance` (`scripts/images.sh`, `.github/workflows/`), mais c'est ce README qui fait foi.
2. Compare le projet à la liste [Ce qu'un projet doit avoir](#ce-quun-projet-doit-avoir) : note ce qui existe, ce
   qui manque, et ce qui s'écarte.
3. Reproduis la méthode telle qu'elle est décrite, sans l'adapter à tes habitudes. Si un point te semble
   discutable ou impossible dans ce projet, signale-le au lieu de le changer.
4. Ne copie jamais de secret, de jeton ni d'URL interne : les valeurs sensibles restent dans les secrets et
   variables du projet.
5. À la fin, résume ce qui a été ajouté, ce qui a été modifié, les écarts qui restent, et ce qui doit être fait
   à la main (rulesets, droits sur les paquets GHCR, secrets).

## Où en sont les projets

| Projet | État |
|---|---|
État au 29/11/2026.

| Projet | État |
|---|---|
| `abnd-corp/gouvernance` | Sur `main` : le contrôle de branche source (`branche-source.yml`), mais il n'accepte vers `dev` que `feature/*` et `dependabot/*`, donc `fix/…` est refusé. La partie images (empreinte par service, manifeste, tags d'étape, nettoyage) existe seulement dans la PR #57, **pas encore fusionnée**. Nulle part : déploiement par digest, vérification, tests de recette, feu vert vers `main`, retour arrière. |
| Dépôts de `abnd-corp` | Les 16 dépôts de projet ont les trois branches et appellent le contrôle de branche source. **Aucun** ne suit la partie images. Abatelier construit encore à la fusion dans `main` (ancien `publier-image.yml`), donc l'inverse de cette méthode. |
| `duck` | À aligner : utilise `latest`, reconstruit tous les services à chaque fusion, pas de manifeste, pas de nettoyage, pas de vérification. Le principe (build sur `dev`, promotion par empreinte du code) est déjà bon. |
| `traintracks` | Origine du modèle, avec ses propres workflows. Doit passer aux workflows partagés. |
