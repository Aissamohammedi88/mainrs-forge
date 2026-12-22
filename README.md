<div align="center">

# 🔨 mainrs-forge

**L'écosystème compagnon de `main.rs` — de la rigueur mesurable, zéro simulation**

*Audit cryptographique des exécutions · contrats vérifiés · benchmarks reproductibles*

![Rust](https://img.shields.io/badge/rust-1.100.1-dea584?logo=rust&logoColor=white)
![Tests](https://img.shields.io/badge/tests-23%2F23_passing-brightgreen)
![Edition](https://img.shields.io/badge/edition-2021-blue)
![Version](https://img.shields.io/badge/version-0.1.0-blue)
![Plateforme](https://img.shields.io/badge/plateforme-linux_x86--64-lightgrey)

`unzip mainrs-forge.zip` et vous avez **tout** : les sources (2 644 lignes),
les 23 tests verts, les 3 binaires précompilés, les rapports JSON signés
Ed25519 et les mesures brutes. Rien à chercher ailleurs, rien à croire sur
parole.

</div>

---

## Sommaire

1. [Un projet, une promesse](#un-projet-une-promesse)
2. [Ce que `unzip mainrs-forge.zip` met sur votre disque](#ce-que-unzip-mainrs-forgezip-met-sur-votre-disque)
3. [Démarrage rapide — trois chemins](#démarrage-rapide--trois-chemins)
4. [1. mainrs-audit — sceller, vérifier, rejouer](#1-mainrs-audit--sceller-vérifier-rejouer)
5. [2. mainrs-contracts — contrats et preuves, zéro dépendance](#2-mainrs-contracts--contrats-et-preuves-zéro-dépendance)
6. [3. mainrs-bench — trois mesures, un seul standard : la vérité](#3-mainrs-bench--trois-mesures-un-seul-standard-la-vérité)
7. [Validation croisée Fortran ↔ Rust](#validation-croisée-fortran--rust)
8. [Reproduire chaque chiffre de ce README](#reproduire-chaque-chiffre-de-ce-readme)
9. [Anatomie du code — 2 644 lignes](#anatomie-du-code--2-644-lignes)
10. [Environnement de référence](#environnement-de-référence)
11. [Limites connues (en toute honnêteté)](#limites-connues-en-toute-honnêteté)
12. [FAQ / Dépannage](#faq--dépannage)
13. [Licence](#licence)

## Un projet, une promesse

Un projet `main.rs` vit ou meurt sur trois questions que personne ne pose
sérieusement : *cette exécution est-elle reproductible ?*, *ce code respecte-t-il
ses propres invariants ?* et *combien coûte vraiment cette rigueur ?*
`mainrs-forge` répond par trois crates Rust qui ne promettent rien qu'elles ne
mesurent : un outil d'audit qui scelle cryptographiquement les exécutions, un
crate de contrats qui refuse de mentir (même quand il ne sait pas prouver), et
une suite de benchmarks dont chaque chiffre est rejouable.

La règle du jeu est simple : **chaque nombre affiché dans ce README provient
d'une mesure ou d'une preuve exécutable**, et les artefacts JSON qui les
portent sont inclus dans le dépôt, la plupart signés Ed25519. Il n'y a ni
simulation, ni estimation à la main, ni « benchmarks typiques » sortis d'un
chapeau. Quand un outil échoue — par exemple parce que `date +%N` n'est pas
reproductible — le rapport d'échec est signé et archivé au même titre que les
succès. C'est le contrat de tout le projet : montrer la vérité, y compris quand
elle est inconfortable.

## Ce que `unzip mainrs-forge.zip` met sur votre disque

L'archive contient **45 fichiers** (~916 Ko). Voici l'arbre complet, annoté :

```text
mainrs-forge/
├── Cargo.toml                  workspace : 3 crates, edition 2021, lto thin
├── Cargo.lock                  versions exactes, gelées
├── README.md                   ce fichier
├── demo.sh                     rejoue toute la démonstration (4 étapes)
├── bin/                        binaires release précompilés (Linux x86-64)
│   ├── mainrs-audit
│   ├── mainrs-bench
│   └── mainrs-contracts
├── crates/
│   ├── mainrs-audit/src/       lib.rs (431 l.) + main.rs CLI (240 l.)
│   ├── mainrs-contracts/src/   lib.rs (355 l.) + interval.rs (455 l.) + main.rs (79 l.)
│   └── mainrs-bench/src/       main.rs (619 l.) + dd.rs (339 l.) + stats.rs (72 l.)
├── examples/
│   ├── tiny.rs                 5 lignes — gabarit minimal (bench compile A/B)
│   └── rich.rs                 49 lignes — version « riche » à comparer
└── artifacts/                  les preuves, signées et datées
    ├── audit.key               clé privée Ed25519 de la démo (130 octets)
    ├── khwarizmi-report.json   rapport scellé reproductible (succès)
    ├── divergence-report.json  rapport scellé NON reproductible (honnêteté)
    ├── proofs.json             7 fonctions × 11 postconditions analysées
    ├── bench-khwarizmi.json    8 pièges de précision + perf (3 méthodes)
    ├── bench-dispatch.json     O(1) vs O(n) : p50/p99/p99.9/σ/IQR
    ├── bench-compile.json      temps + taille binaire (rustc 1.100.1)
    └── runs/                   captures brutes stdout/stderr de chaque run
```

Deux mots sur `artifacts/` : ce sont les **pièces comptables** du projet. Le
rapport `khwarizmi-report.json` scelle deux exécutions du solveur Fortran
`khwarizmi` (commande `../khwarizmi 1 10 0 0 0 39`) : les deux runs produisent
exactement la même empreinte SHA-256 de stdout (`8a106eba…`, 1 899 octets) et
le sceau est signé par la clé publique `10dbd234…`. À l'opposé,
`divergence-report.json` scelle `sh -c "date +%N"` : les deux runs divergent
(horodatage nanoseconde oblige), le rapport le dit sans détour
(`"reproducible": false`) et **il est signé lui aussi** — un échec documenté
vaut mieux qu'un succès prétendu.

## Démarrage rapide — trois chemins

**Chemin A — 30 secondes, rien à compiler** (binaires inclus) :

```bash
unzip mainrs-forge.zip && cd mainrs-forge
bin/mainrs-audit verify --report artifacts/khwarizmi-report.json --key artifacts/audit.key
bin/mainrs-contracts prove --json /dev/null   # affiche les preuves dans le terminal
bin/mainrs-bench dispatch --n 256 --samples 64000
```

**Chemin B — depuis les sources** :

```bash
cargo build --release      # binaires dans target/release/
cargo test                 # 23 tests verts : 5 audit + 10 contracts + 8 bench
```

**Chemin C — la démonstration complète** :

```bash
./demo.sh                  # dépose tout dans artifacts/
```

`demo.sh` enchaîne quatre étapes : **[1]** `mainrs-audit` scelle deux
exécutions du solveur `../khwarizmi` puis `verify --rerun` rejoue et compare ;
**[2]** `mainrs-contracts prove` recalcule les preuves par intervalles ;
**[3]** les trois benchmarks (`khwarizmi`, `dispatch`, `compile`) ; **[4]** un
récapitulatif des artefacts écrits. Le script choisit intelligemment ses
binaires : `bin/` s'ils existent, sinon `target/release/`, sinon
`cargo run --release` en dernier recours.

## 1. mainrs-audit — sceller, vérifier, rejouer

La question : *ai-je le droit d'affirmer que ce programme produit toujours la
même sortie ?* La réponse de `mainrs-audit` tient en trois sous-commandes :

```bash
mainrs-audit keygen --out audit.key
mainrs-audit seal   --key audit.key --runs 2 --out report.json \
                    --captures runs/ -- ./main.rs --input data.txt
mainrs-audit verify --report report.json --key audit.key --rerun
mainrs-audit hash   ./main.rs        # empreinte du binaire lui-même
```

Ce que `seal` fait, pour **chaque exécution** : hacher stdout en SHA-256,
hacher stderr, compter les octets de chaque flux, relever le code de sortie,
écrire la capture brute dans `--captures`. Puis il construit une **empreinte
canonique** couvrant `argv`, `cwd` et les empreintes de sortie, et signe le
rapport entier en **Ed25519**. Le fichier JSON contient tout : la commande, le
répertoire, chaque run, le verdict, la clé publique et la signature.

Ce que `verify` fait : recalculer l'empreinte canonique, vérifier la signature
Ed25519, et — avec `--rerun` — **réexécuter la commande** et comparer aux
sceaux d'origine. Les codes de sortie sont sans ambiguïté : `0` = vérifié,
`2` = erreur d'utilisation ou d'exécution, `3` = **la vérification a échoué**
(signature invalide, rapport retouché, divergences constatées). Modifiez un
seul octet du rapport ou de la commande et vous obtiendrez un 3.

Choix assumé, documenté dans le code : les **durées**, l'horodatage et
l'environnement complet sont enregistrés à titre informatif mais **exclus de
l'empreinte**. Le rapport de démo montre la différence : les deux runs ont
duré 0.96 ms et 0.70 ms — non scellés, car sceller le temps casserait la
reproductibilité pour de mauvaises raisons ; leurs sorties, elles, sont
bit-à-bit identiques et scellées.

## 2. mainrs-contracts — contrats et preuves, zéro dépendance

Ce crate ne télécharge **rien** — son `Cargo.toml` l'écrit noir sur blanc :
`# zéro dépendance : la rigueur ne doit rien télécharger.` Trois niveaux de
rigueur, du plus runtime au plus statique :

1. **À l'exécution** — la macro `contract!` insère les préconditions
   (`requires`) à l'appel et les postconditions (`ensures`) au retour ; une
   violation provoque un panic nommé (`requires violé : x >= i64::MIN / 2`…),
   avec l'expression fautive dans le message :

   ```rust
   contract! {
       pub fn double(x: i64) -> i64
       requires [x >= i64::MIN / 2, x <= i64::MAX / 2]
       ensures [|r| r == 2 * x]
       body { x + x }
   }
   ```

2. **À la compilation** — `static_check!` évalue la condition par const-eval ;
   une violation **refuse la compilation**. Rien ne peut « passer en prod » :

   ```rust
   static_check!(DOUBLE_21, double_const(21) == 42);   // passe
   // static_check!(BAD, double_const(i64::MAX) > 0);  // refuse de compiler
   ```

3. **Par interprétation abstraite** — un domaine d'intervalles `i64`
   ([`interval.rs`](crates/mainrs-contracts/src/interval.rs), 455 lignes) avec
   un opérateur `Sqr` corrélé : x² ≥ 0 est prouvable, contrairement à x·y où
   la corrélation entre boîtes est perdue. Le verdict est sain mais incomplet :
   jamais de faux « prouvé », un refus explicite avec sa raison.

Résultats recalculez-les vous-même (`mainrs-contracts prove --json
proofs.json`), tels qu'inclus dans [`artifacts/proofs.json`](artifacts/proofs.json) :

| Fonction | Corps | Verdict |
|---|---|---|
| `abs` | `\|x\|` | ✅ 2/2 postconditions |
| `double` | `x + x` | ✅ 2/2 — la `requires` prouve l'absence de débordement |
| `double_signe` | `x + x` | ✅ 2/2 — domaine symétrique ±i64::MAX/2 |
| `carre` | `x²` sur `[-3, 3]` | ✅ 1/1 — x² ∈ [0, 9] |
| `abs_double` | `\|double(x)\|` | ✅ 2/2 — composition de deux preuves |
| `carre_entier` | `x²` sur i64 complet | ⛔ non concluable : `-i64::MIN` non représentable |
| `fact` | récursif | ⛔ non concluable : induction récursive non supportée |

Bilan : **9/11 postconditions prouvées (82 %)** — et les deux refus sont aussi
informatifs que les preuves, parce qu'ils disent *pourquoi*.

## 3. mainrs-bench — trois mesures, un seul standard : la vérité

### Précision numérique — 8 pièges, validation croisée Fortran

```bash
mainrs-bench khwarizmi --khwarizmi ./khwarizmi --iters 20000 --json bench.json
```

Méthodologie : 200 itérations d'échauffement, puis 20 000 résolutions
mesurées par méthode (p50 = médiane). Le tableau des 8 pièges, tel que mesuré
([`artifacts/bench-khwarizmi.json`](artifacts/bench-khwarizmi.json)) —
chiffres décimaux corrects par rapport à la référence double-double :

| # | Piège | naïf f64 | Citardauq stable | dd interne | vs Fortran |
|---|---|---:|---:|---:|---:|
| 1 | annihilation `1e8` / `1.25e-9` | **0.00** | 16.90 | 33.00 | 33.0 |
| 2 | annihilation `1e10` / `5e-11` | **0.00** | 16.44 | 33.00 | 33.0 |
| 3 | presque tangente `1` / `1+2^-30` | 9.33 | 9.33 | 33.00 | 33.0 |
| 4 | annihilation `1e12` / `1e-12` | **0.00** | 16.70 | 33.00 | 33.0 |
| 5 | quasi-débordement `b = -1e154` | **0.00** | 17.01 | 33.00 | 33.0 |
| 6 | racine double `(x-7)²` | 33.00 | 33.00 | 33.00 | 33.0 |
| 7 | complexes `x² + x + 1 = 0` | 0.00 | 0.00 | — | 33.0 |
| 8 | carrés négatifs `-2x² - 4x + 30` | 33.00 | 33.00 | 33.00 | 33.0 |

Lecture honnête : `0.00` signifie *échec, NaN ou racine fausse* — la formule
naïve détruit littéralement toute l'information sur les pièges d'annihilation.
Le piège 7 (complexe) affiche `—` pour la référence interne car aucune valeur
f64 à 33 chiffres n'y est disponible ; la comparaison se fait alors sur la
partie réelle contre le binaire Fortran. Et le coût de la rigueur est affiché
sans détour :

| Méthode | p50 | p99 | Résolutions/s |
|---|---:|---:|---:|
| naïf f64 | 37 ns | 44 ns | 26.55 M |
| Citardauq stable | 39 ns | 47 ns | 25.39 M |
| double-double (~32 ch) | 303 ns | 308 ns | 3.25 M |

**×8.19** entre naïf et double-double : la précision à 33 chiffres se paie,
et le bench ne cache ni le prix ni le gain.

### Dispatch O(1) vs O(n)

```bash
mainrs-bench dispatch --n 1024 --samples 200000 --json dispatch.json
```

Tout est déterministe : clés tirées par `splitmix64` (germe `0x5EED`), ordre
de consultation mélangé par Fisher-Yates (germe `0xC0FFEE`). La mesure se fait
par **blocs de 64 consultations** : la cible de 200 000 consultations devient
196 cycles × 1 024 clés = 200 704 consultations, soit exactement **3 136
échantillons par méthode** — chaque échantillon valant des nanosecondes par
consultation. Résultats :

| | O(1) — table hachée | O(n) — scan linéaire | Rapport |
|---|---:|---:|---:|
| p50 | **9.20 ns** | 294.25 ns | **×32.0** |
| p99 | 11.23 ns | 373.47 ns | ×33.2 |
| p99.9 | 80.86 ns | 426.23 ns | ×5.3 |
| σ | 5.86 ns | 16.48 ns | — |
| IQR | 0.64 ns | 1.38 ns | — |
| ops/s | 105.78 M | 3.35 M | ×31.6 |

Le détail qui enseigne quelque chose : aux p99.9, le rapport tombe de ×33 à
×5 — les extrêmes sont dominés par le bruit système (branchements de cache,
planificateur), pas par l'algorithme. Un benchmark honnête montre les
centiles extrêmes au lieu de les masquer.

### Compilation A/B

```bash
mainrs-bench compile --name gabarit --src examples/tiny.rs \
                     --name riche --src examples/rich.rs --json compile.json
```

Sur rustc **1.100.1 (20ddd0171 2026-11-25)**,
[`artifacts/bench-compile.json`](artifacts/bench-compile.json) :

| Source | Temps | Taille binaire |
|---|---:|---:|
| `examples/tiny.rs` (5 lignes) | 0.070 s | 4.49 Mo (4 492 360 o) |
| `examples/rich.rs` (49 lignes) | 0.275 s | 4.53 Mo (4 530 672 o) |

49 lignes au lieu de 5 coûtent **×3.92** en temps de compilation pour une
taille de binaire quasi identique (**×1.009**) — le gros du binaire est le
runtime Rust, pas votre code. La RAM n'est pas mesurée ici : `/usr/bin/time`
est absent de la machine de référence, le JSON le signale explicitement
(`peak_rss: null`) au lieu d'inventer un chiffre.

## Validation croisée Fortran ↔ Rust

[`crates/mainrs-bench/src/dd.rs`](crates/mainrs-bench/src/dd.rs) (339 lignes)
est un **portage fidèle** du moteur double-double de `khwarizmi.f90` :
algorithme de Knuth/Dekker, cascade de quotients, double affinage de Newton
avec accumulation. Ce n'est pas une « inspiration » : le bench rejoue les 8
pièges **contre le binaire Fortran réel** quand `--khwarizmi` est fourni, en
lisant ses sorties `x1 = …` / `x2 = …`, et confirme 33.0 chiffres sur les 8
pièges, complexes compris. La validation à ~33 chiffres contre la référence
quadruple reste du ressort de `khwarizmi --tests` ; côté Rust, la comparaison
sous-ulp contre la paire double-double donne le même 33.00. Deux implémentations
indépendantes qui se retrouvent à la virgule près : c'est le seul critère de
vérité accepté ici.

## Reproduire chaque chiffre de ce README

| Chiffre annoncé | Commande | Artefact témoin |
|---|---|---|
| empreinte `8a106eba…` × 2 runs, sceau `504b5c04…` | `bin/mainrs-audit verify --report artifacts/khwarizmi-report.json --key artifacts/audit.key` | `khwarizmi-report.json` |
| divergence `date +%N` détectée | `sh -c "date +%N"; sleep 0.01; sh -c "date +%N"` | `divergence-report.json` |
| 9/11 postconditions | `bin/mainrs-contracts prove --json p.json` | `proofs.json` |
| 0.00 naïf / 33.00 dd / ×8.19 | `bin/mainrs-bench khwarizmi --khwarizmi ../khwarizmi --iters 20000` | `bench-khwarizmi.json` |
| 9.20 ns vs 294.25 ns (×32.0) | `bin/mainrs-bench dispatch --n 1024 --samples 200000` | `bench-dispatch.json` |
| 0.070 s vs 0.275 s (×3.92) | `bin/mainrs-bench compile --name gabarit --src examples/tiny.rs --name riche --src examples/rich.rs` | `bench-compile.json` |

Les temps de latence dépendent de votre machine (les *ratios* sont bien plus
stables que les valeurs absolues) ; les chiffres de précision, eux, sont
identiques partout — c'est exactement le but du moteur double-double.

## Anatomie du code — 2 644 lignes

| Fichier | Lignes | Rôle |
|---|---:|---|
| `crates/mainrs-audit/src/lib.rs` | 431 | sceau SHA-256, empreinte canonique, signature Ed25519 |
| `crates/mainrs-audit/src/main.rs` | 240 | CLI : `keygen` / `seal` / `verify` / `hash`, codes de sortie 0/2/3 |
| `crates/mainrs-contracts/src/lib.rs` | 355 | macros `contract!` et `static_check!` |
| `crates/mainrs-contracts/src/interval.rs` | 455 | domaine d'intervalles i64, opérateur `Sqr` corrélé |
| `crates/mainrs-contracts/src/main.rs` | 79 | CLI `prove --json` |
| `crates/mainrs-bench/src/main.rs` | 619 | trois modes : `khwarizmi`, `dispatch`, `compile` |
| `crates/mainrs-bench/src/dd.rs` | 339 | portage Rust du moteur double-double de `khwarizmi.f90` |
| `crates/mainrs-bench/src/stats.rs` | 72 | p50/p99/p99.9, σ, IQR — une valeur = une opération |
| `examples/tiny.rs` + `rich.rs` | 5 + 49 | cobayes du bench compile A/B |

## Environnement de référence

Toutes les mesures de ce README proviennent de cette configuration, incluse
dans les artefacts pour que les comparaisons restent honnêtes :

- **Rust** : rustc 1.100.1 (20ddd0171 2026-11-25), edition 2021 ;
- **profil release** : `lto = "thin"`, `codegen-units = 1` ;
- **plateforme** : Linux x86-64 ;
- **dépendances** : `mainrs-audit` → `sha2 0.10`, `ed25519-dalek 2`,
  `serde 1`, `serde_json 1` · `mainrs-bench` → `serde 1`, `serde_json 1` ·
  `mainrs-contracts` → **aucune**.

## Limites connues (en toute honnêteté)

- `mainrs-audit` scelle les **sorties**, pas le code exécuté : pour sceller le
  binaire lui-même, hachez-le aussi (`mainrs-audit hash ./main.rs`) et
  archivez l'empreinte avec le rapport ;
- la macro `contract!` couvre les types simples (`i64`…) ; génériques et types
  composés passent par des fonctions classiques ;
- l'interpréteur abstrait ne prouve pas les propriétés corrélées (`2x >= x`
  pour x ≥ 0 n'est pas exprimable avec des boîtes) ni l'induction récursive —
  il refuse au lieu de prétendre ;
- `/usr/bin/time` absent → la RAM de compilation n'est pas mesurée (le JSON le
  signale), seuls le temps et la taille le sont ;
- les latences absolues (ns) dépendent de la machine ; seule la reproduction
  *sur une même machine* est comparable chiffre à chiffre.

## FAQ / Dépannage

**`verify` sort avec le code 3 — que s'est-il passé ?**
Trois causes possibles : la signature ne correspond plus (rapport retouché),
la clé ne correspond pas (comparez `public_key_hex`), ou `--rerun` a constaté
une divergence de sortie. Le code 2 signale pour sa part une erreur
d'utilisation.

**Un rapport « non reproductible », c'est un bug ?**
Non — c'est une **conclusion signée**. `date +%N` ne peut pas être
reproductible, et `divergence-report.json` en témoigne avec les deux empreintes
divergentes nommément. L'échec honnête et archivé fait partie du contrat.

**`../khwarizmi` est introuvable sur ma machine.**
Seule la validation croisée Fortran est concernée : le bench `khwarizmi`
fonctionne sans elle, la colonne « vs Fortran » devient `n/a`, et la référence
interne double-double reste complète.

**Les binaires de `bin/` ne se lancent pas chez moi.**
Ils sont compilés pour Linux x86-64 (rustc 1.100.1). Ailleurs :
`cargo build --release`, les mêmes outils sortent dans `target/release/`.

**Comment sceller *mon* programme ?**
`mainrs-audit keygen --out key.pem && mainrs-audit seal --key key.pem --runs 2
--out report.json -- ./votre-programme vos-arguments`. Deux runs suffisent à
révéler une non-reproductibilité ; augmentez `--runs` si vous voulez plus de
confiance, et ajoutez `mainrs-audit hash ./votre-programme` pour lier le code
au sceau.

## Licence

<!-- À compléter : choix de licence (MIT, Apache-2.0, …) non tranché -->
Aucune licence n'est encore définie pour ce dépôt — ajoutez un fichier
`LICENSE` avant toute publication.
