# Dual Web Reference

[English](README.md)

Ce dépôt étudie les fichiers de gouvernance, leurs relations documentaires et leurs accès HTTP enregistrés.

## Citer le corpus et l’étude associée

Gautier Dorval (2026). [Dual Web Reference : corpus d’observation versionné, M1 et M2](https://doi.org/10.5281/zenodo.24686744). Jeu de données, version 1.0.0, publié le 30 novembre 2026. Zenodo. [Toutes les versions](https://doi.org/10.5281/zenodo.24686743).

Cette archive regroupe les éditions internes existantes sans les renommer. Pour une analyse, préciser aussi M1 `2026-09-15_2026-10-15-r2` ou M2 `2026-10-15_2026-11-15-r1` et le SHA-256 de son catalogue. Identifier séparément le logiciel utilisé lorsque nécessaire. Les populations et couvertures de M1 et M2 diffèrent ; leurs comptes n’établissent pas une croissance.

Le rapport associé est une publication distincte : Gautier Dorval (2026), [Dual Web : architecture documentaire de la gouvernance interprétative et observation des ressources publiées](https://doi.org/10.5281/zenodo.24686684), version 1.0.0, publié le 30 novembre 2026, Zenodo. [Toutes les versions du rapport](https://doi.org/10.5281/zenodo.24686683). Le corpus complète ce rapport ; le rapport ne remplace pas la citation des données.

`CITATION.cff` propose la citation préférée de l’archive de données. Fichiers BibTeX : `docs/publications/zenodo-24686744.bib` (corpus) et `docs/publications/zenodo-24686684.bib` (rapport). [Export de citation du corpus](https://zenodo.org/records/24686744/export/bibtex) · [Export de citation du rapport](https://zenodo.org/records/24686684/export/bibtex).


<!-- dwr:begin current-edition -->
## Mois 2 : accès automatisés, profil B

`2026-10-15_2026-11-15-r1` · accessible publiquement ; référence approuvée ; aucune évaluation scientifique indépendante documentée.

**223 accès automatisés sélectionnés · 135 ressources distinctes site/chemin · 3 sites dans un même écosystème.**

Du 15 octobre au 14 novembre 2026 inclus, UTC. Population documentaire principale, GET 200, niveau d’origine fournisseur enregistré, rôles d’entraînement et de recherche seulement.

103 accès classés entraînement ; 120 classés recherche. Ces étiquettes ne démontrent ni entraînement effectif, ni compréhension, ni citation, ni effet causal.

Couverture : 27 dates archivées sur 31, dont 27 à couverture partielle déclarée. Dates indisponibles : 2026-10-17, 2026-10-25, 2026-10-26, 2026-10-27. Les dates absentes ne valent pas zéro ; un zéro observé signifie aucune ligne sélectionnée consignée sous cette couverture.

Les accès à la demande restent retenus (U0, compte null, initiative inconnue). Le classificateur n’est pas attesté et les époques de mesure ne sont pas résolues. La croissance M1/M2 n’est pas qualifiée et reste null. Aucun graphe source M2 n’est qualifié.

Le profil B expose des détails mensuels par ressource et acteur, avec des marges quotidiennes par site et rôle. Les familles documentaires sont uniquement mensuelles. De petits groupes et des informations auxiliaires peuvent encore révéler des cellules automatisées : ce profil n’est pas une anonymisation ni une garantie universelle de non-reconstruction.

[Lire M2 et sa méthode](docs/fr/edition-automatisee.md) · [Catalogue](data/editions/2026-10-15_2026-11-15-r1/catalog.json) · [Ressources](data/editions/2026-10-15_2026-11-15-r1/resource-summary.csv) · [Accès](data/editions/2026-10-15_2026-11-15-r1/consultations.csv) · [Couverture](data/editions/2026-10-15_2026-11-15-r1/coverage.csv) · [Index des éditions](data/index.json).

`data/latest.json` consigne séparément la candidate et la référence approuvée. L’approbation exige un reçu valide couvrant le contenu exact de l’édition. Disponibilité, revue propriétaire et évaluation scientifique indépendante restent distinctes.

<picture><source media="(max-width: 640px)" srcset="data/editions/2026-10-15_2026-11-15-r1/figures/G02.fr.compact.svg"><img src="data/editions/2026-10-15_2026-11-15-r1/figures/G02.fr.svg" alt="Accès mensuels par rôle enregistré d’entraînement et de recherche ; couverture partielle." width="960"></picture>

[Comptes mensuels exacts par rôle (CSV)](data/editions/2026-10-15_2026-11-15-r1/figures/G02.csv) · [Accès sélectionnés par date](data/editions/2026-10-15_2026-11-15-r1/figures/G01.fr.svg).
<!-- dwr:end current-edition -->

## Archive du mois 1 : instantané documentaire et accès consignés

Les sections qui suivent décrivent uniquement M1. M2 utilise le contrat distinct des accès automatisés ci-dessus ; ces comptes ne doivent pas être comparés comme une croissance.

<!-- dwr:begin edition-state -->
Édition r2 : accessible publiquement ; référence non approuvée ; aucune évaluation scientifique indépendante documentée. r1 reste accessible comme édition historique figée et non approuvée.
<!-- dwr:end edition-state -->

<!-- dwr:begin headline -->
**174 URL documentaires touchées · 245 accès · 3 sites d’un même écosystème.** Du 15 septembre au 14 octobre 2026 inclusivement, en UTC.

[Voir le cas Gautier Dorval](cases/gautierdorval.com/README.fr.md) : partir de la politique IA, distinguer identité, sources et limites, puis examiner les relations de l’instantané.

Sélection principale : requêtes GET 200 de rôles IA, origine fournisseur enregistrée comme vérifiée par correspondance avec des plages IP officielles. **Couverture partielle déclarée.** Une requête ne prouve ni compréhension, ni adoption, ni effet causal.

**6** accès visaient `llms.txt` et **239** les autres fichiers. La part de 97.6 % hors `llms.txt` décrit cette sélection ; elle ne mesure pas une préférence. Parmi les 269 ressources principales ayant des lignes, tous acteurs, méthodes et statuts confondus, 174 ont été touchées dans la sélection principale. Ce dénominateur n’est pas l’inventaire historique complet du Web documentaire.

Par ressource avec lignes : 6/3 = 2 accès pour `llms.txt`, contre 239/266 = 0.90 ailleurs. Disponibilité et exposition ne sont pas contrôlées.

GPTBot : 200 ; OAI-SearchBot : 14 ; PerplexityBot : 16 ; ChatGPT-User : 15. La famille OpenAI représente 229/245 accès ; ce n’est pas une part de marché de tous les agents.

Hors récupérations à la demande : 230 accès automatisés sur 12 jours ; les trois journées les plus actives en portent 185, soit 80.4 %. 133 des 174 couples ont des accès sur un seul jour.

Exclusion explicite : 17 requêtes sous ces quatre noms ont une **vérification d’origine échouée selon le producteur**, sur 262 requêtes des seuls niveaux fournisseur vérifié et vérification échouée retenus. Aucune usurpation n’est démontrée. Sur PAGUP : aucun GET 200 de `llms.txt` dans cette sélection et cette fenêtre ; un accès antérieur reste possible.

Strate réseau déclarée distincte sur la population documentaire principale : 412 GET 200 de rôles IA, dont 361 enregistrés comme Meta-ExternalAgent. Son prédicat d’origine reste en revue ; ces requêtes ne sont jamais additionnées à la sélection d’origine fournisseur.
<!-- dwr:end headline -->

## Publication de recherche associée

<!-- dwr: badge en ligne pour GitHub --> <a href="https://doi.org/10.5281/zenodo.24422492"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.24422492.svg" alt="DOI du livre 10.5281/zenodo.24422492"></a>

**DOI du livre** [10.5281/zenodo.24422492](https://doi.org/10.5281/zenodo.24422492)

Gautier Dorval (2026). [Gouvernance interprétative des systèmes d’IA : fidélité de reconstruction, architectures de contrôle et études empiriques préliminaires](https://doi.org/10.5281/zenodo.24422492). Version 1.0.0. Zenodo.

La monographie situe les observations du web documentaire dans un cadre reliant publication, contexte gouverné et admission d’actions. Le livre se cite par son DOI ; ces données se citent par leur édition datée et l’empreinte de leur catalogue.

Édition intégrale française et anglaise, dossiers de preuves et archive de reproduction. [Citation du livre au format BibTeX](https://zenodo.org/records/24422492/export/bibtex) · [ORCID de l’auteur](https://orcid.org/0009-0000-2056-3271).

Le dépôt fournit aussi le fichier de citation `docs/publications/zenodo-24422492.bib`.

### Rapport sur le SEO interprétatif

**[SEO interprétatif : qualité des sources, Dual Web et gouvernance interprétative](https://doi.org/10.5281/zenodo.24950980)** · Gautier Dorval · Rapport 1.0.0 · Zenodo · 7 décembre 2026.

Le rapport relit séparément M1 r2 et M2 r1. Il distingue les requêtes HTTP sélectionnées, les ressources distinctes et les dates observées, puis délimite ce que chaque population permet de conclure.

[Exporter la citation en BibTeX](https://zenodo.org/records/24950980/export/bibtex) · `docs/publications/zenodo-24950980.bib` · [Toutes les versions](https://doi.org/10.5281/zenodo.24950979).

## Lire un instantané documentaire

La politique IA du cas Gautier Dorval part de `/en/ai-use-policy/` (français : `/ai-usage-policy/`). Son entrée machine déclarée est `/.well-known/ai-governance.json`. L’instantané du cas est daté dans sa fiche ; ces liens documentaires ne sont pas une session observée. Les chemins restent copiables pour éviter de créer du trafic depuis cette présentation.

## Deux lectures complémentaires

<!-- dwr:begin figures-main -->
<picture><source media="(max-width: 640px)" srcset="figures/2026-09-15_2026-10-15-r2/G02.fr.compact.svg"><img src="figures/2026-09-15_2026-10-15-r2/G02.fr.svg" alt="Barres horizontales empilées, trois sites et par site, répartissant les requêtes GET 200 des rôles IA à origine fournisseur entre /llms.txt et les autres fichiers de gouvernance ; comptes, totaux et parts sont écrits sous chaque barre." width="960"></picture>

Table de données : [G02.csv](figures/2026-09-15_2026-10-15-r2/G02.csv)

<picture><source media="(max-width: 640px)" srcset="figures/2026-09-15_2026-10-15-r2/G05.fr.compact.svg"><img src="figures/2026-09-15_2026-10-15-r2/G05.fr.svg" alt="Trois listes de barres horizontales classées, une par site, des dix fichiers de la population principale ayant le plus de requêtes GET 200 IA à origine fournisseur." width="960"></picture>

Table de données : [G05.csv](figures/2026-09-15_2026-10-15-r2/G05.csv)
<!-- dwr:end figures-main -->

## Trois cas, un même écosystème

<!-- dwr:begin cases -->
| Site | Angle | Page de départ | Ressources | GET 200 IA à origine fournisseur sur ces ressources |
|---|---|---|---:|---:|
| [gautierdorval.com](cases/gautierdorval.com/README.fr.md) | Identité d’une personne, et distinction entre définitions, affirmations, sources, limites et contenus ordinaires du site. | `/en/ai-use-policy/` (EN ; FR : `/ai-usage-policy/`) | 9 | 10 |
| [pagup.com](cases/pagup.com/README.fr.md) | Contexte d’une organisation, périmètre de son offre, références et limites documentaires. | `/ai-usage-policy/` | 9 | 13 |
| [better-robots.com](cases/better-robots.com/README.fr.md) | Contexte d’un produit, capacités déclarées, limites, et différence entre la publication d’une règle et le comportement effectif d’un robot. | `/governance/ai-usage-policy` | 9 | 15 |

Les trois sites appartiennent à l’écosystème d’un même auteur : trois applications d’une même démarche, pas trois réplications indépendantes. robots.txt est exclu de la dernière colonne.
<!-- dwr:end cases -->

## Méthode et données

1. Délimiter les fichiers et leurs fonctions dans un registre daté.
2. Conserver les catégories, méthodes et statuts enregistrés.
3. Appliquer le périmètre principal et les contrôles de diffusion.
4. Recalculer tables, indicateurs et figures depuis les mêmes observations.

[Comprendre les fichiers](docs/fr/roles-des-fichiers.md) · [Méthode](docs/fr/methode.md) · [Attribution](docs/fr/attribution.md) · [Confidentialité](docs/fr/confidentialite.md) · [Reproduction](docs/fr/reproduction.md).

[Catalogue r2](data/editions/2026-09-15_2026-10-15-r2/catalog.json) · [Métriques](data/editions/2026-09-15_2026-10-15-r2/metrics.json) · [Ressources](data/editions/2026-09-15_2026-10-15-r2/resources.csv) · [Accès](data/editions/2026-09-15_2026-10-15-r2/consultations.csv) · [Relations](data/editions/2026-09-15_2026-10-15-r2/links.csv).

## Présentations éditoriales dans l’écosystème

- [Gautier Dorval : portée et interprétation de l’observation](https://gautierdorval.com/blogue/observation-terrain/dual-web-reference/).
- [Pagup : lecture opérationnelle de la preuve](https://pagup.com/preuves/dual-web-reference/).

Ces présentations relient DWR au concept de Dual Web et à l’écosystème. Le dépôt demeure la source canonique des données. Leur publication ne vaut ni approbation de référence ni évaluation scientifique indépendante.

## Limites essentielles

Trois sites d’un seul écosystème ne sont pas trois réplications indépendantes. La couverture est partielle, les voies de découverte ne sont pas établies et l’origine fournisseur reste une classification du producteur. Un GET 200 ne prouve ni lecture sémantique, ni adoption, ni meilleure réponse, ni effet SEO. Les données privées de collecte ne sont pas réexécutables depuis ce dépôt. [Limites détaillées](docs/fr/limites.md).

Accès, récupération et restitution dans une réponse sont distincts : un accès ne montre ni qu’un système a récupéré le fichier ni ce qu’une réponse en restitue. La fidélité de cette restitution est définie comme [fidélité interprétative](https://gautierdorval.com/definitions/fidelite-interpretative/) et exige des réponses, que ce dépôt ne collecte pas (limite 11).

## Dates, éditions et maintenance

<!-- dwr:begin dates -->
| Date ou état | Valeur |
|---|---|
| Édition | `2026-09-15_2026-10-15-r2` |
| Statut | accessible publiquement ; référence non approuvée ; aucune évaluation scientifique indépendante documentée |
| Disponibilité | `publicly_accessible` |
| Approbation de référence | `not_approved` |
| Période mesurée | du 15 septembre au 14 octobre 2026 inclusivement, en UTC |
| period_start_inclusive | `2026-09-15` |
| period_end_exclusive | `2026-10-15` |
| last_included_date | `2026-10-14` |
| extracted_at | `2026-10-16T22:57:16.784712Z / 2026-10-16T22:58:54.949414Z` |
| source_snapshot_at | `2026-10-16T12:30:48Z` |
| graph_snapshot_at | better-robots.com `2026-10-06`, gautierdorval.com `2026-10-14`, pagup.com `2026-10-06` |
| generated_at | `2026-10-19` |
| approved_release_at | `null` |
| revised_at | `2026-10-19` |
| latest_available_data_date | `2026-10-14` |
| Mises à jour | actualisation périodique prévue ; préparation manuelle (automatisation non activée) |
<!-- dwr:end dates -->

[Statuts et revue](docs/fr/mises-a-jour.md) · [CHANGELOG](CHANGELOG.md) · [CITATION.cff](CITATION.cff) · [NOTICE](NOTICE.md) · [CONTRIBUTING](CONTRIBUTING.md) · [SECURITY](SECURITY.md).

Prévisualisation locale, sans publication ni cadence active :

```powershell
python -I scripts/dwr.py analyze
python -I scripts/dwr.py render
python -I scripts/dwr.py build-site
python -m http.server 8000 --directory site/dist --bind localhost
```

## Référence doctrinale archivée

L’[édition doctrinale SSA-E + A2 + Dual Web 1.4.0](https://doi.org/10.5281/zenodo.24789241) de Gautier Dorval, publiée le 3 décembre 2026, fournit un rapport anglais avec résumé français et des fichiers sources préservés. [Export BibTeX](https://zenodo.org/records/24789241/export/bibtex), aussi fourni dans `docs/publications/zenodo-24789241.bib`.

Cette référence doctrinale est distincte des observations M1/M2 et des éditions du corpus ou de l’étude. Leurs citations préférées, éditions figées, statuts d’approbation et droits par composant restent inchangés.
