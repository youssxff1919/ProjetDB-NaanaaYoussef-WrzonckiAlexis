# Projet Bases de données – Plateforme CTF

- **Module :** XTI107 – Bases de données 1 : Concepts de base
- **Binôme :** Youssef NAANAA – Alexis WRZONCKI
- **Sujet choisi :** Sujet n°1 – CTF (Capture The Flag)

---

## Sommaire

1. [Contexte et choix du sujet](#1-contexte-et-choix-du-sujet)
2. [Le MCD](#2-le-mcd)
3. [Dictionnaire des données](#3-dictionnaire-des-données)
4. [Des règles de gestion aux cardinalités](#4-des-règles-de-gestion-aux-cardinalités)
5. [Justification des choix de modélisation](#5-justification-des-choix-de-modélisation)
6. [Respect de la 3FN](#6-respect-de-la-3fn)
7. [Règles non représentables dans le MCD](#7-règles-non-représentables-dans-le-mcd)
8. [Améliorations apportées](#8-améliorations-apportées)
9. [Organisation du dépôt et du travail en binôme](#9-organisation-du-dépôt-et-du-travail-en-binôme)

---

## 1. Contexte et choix du sujet

Une association étudiante de cybersécurité veut sa propre plateforme pour organiser des CTF tout au long de l'année. Des équipes de joueurs s'inscrivent à des événements, résolvent des épreuves en soumettant des *flags*, peuvent débloquer des indices payants en points, et sont classées par score.

Nous avons choisi ce sujet car il correspond directement à notre formation (cybersécurité et réseaux). Il pose aussi des questions de sécurité intéressantes dans la base elle-même, comme le stockage des mots de passe et des flags sous forme hachée.

## 2. Le MCD

Le MCD a été produit avec l'outil de modélisation **Looping**. Il est fourni à la racine du dépôt :

| Fichier | Contenu |
|---|---|
| `mcd_ctf.loo` | MCD au format Looping |
| `mcd_ctf.png` | Capture d'écran du MCD |

![MCD de la plateforme CTF](mcd_ctf.png)

**Lecture du schéma :**
- les **rectangles jaunes** sont les entités ; l'identifiant est souligné. Les attributs en gras sans soulignement (`pseudo`, `email`, `nom_pays`, `nom_equipe`) sont uniques ;
- les **ovales bleus** sont les associations ;
- le **triangle XT** est une spécialisation : PARTICIPANT se divise en JOUEUR et ORGANISATEUR ;
- la contrainte d'intégrité fonctionnelle (CIF) sur DISQUALIFIER est décrite au § 5.4.

## 3. Dictionnaire des données

| Entité / Association | Attribut | Type envisagé | Remarque |
|---|---|---|---|
| PARTICIPANT | id_participant | INTEGER | identifiant |
| | pseudo | VARCHAR(30) | unique |
| | email | VARCHAR(255) | unique |
| | hash_mdp | CHAR(64) | empreinte SHA-256 en hexadécimal, de taille fixe ; jamais le mot de passe en clair |
| | date_inscription | DATETIME | |
| PAYS | code_pays | CHAR(2) | identifiant (code ISO 3166-1, ex. `FR`) |
| | nom_pays | VARCHAR(60) | unique |
| EQUIPE | id_equipe | INTEGER | identifiant |
| | nom_equipe | VARCHAR(50) | unique |
| | date_creation | DATETIME | |
| EVENEMENT | id_evenement | INTEGER | identifiant |
| | nom_evenement | VARCHAR(100) | |
| | description | TEXT | |
| | date_heure_debut, date_heure_fin | DATETIME | début < fin |
| EPREUVE | id_epreuve | INTEGER | identifiant |
| | titre | VARCHAR(100) | |
| | enonce | TEXT | |
| | difficulte | VARCHAR(9) | valeurs : `facile`, `moyen`, `difficile` |
| | nb_points | INTEGER | > 0 |
| | hash_flag | CHAR(64) | flag haché (SHA-256) |
| DOMAINE | nom_domaine | VARCHAR(50) | identifiant (Web, Crypto, Forensics…) |
| INDICE | id_indice | INTEGER | identifiant |
| | texte_indice | TEXT | |
| | cout_points | INTEGER | ≥ 0 |
| SOUMISSION | id_soumission | INTEGER | identifiant |
| | date_heure | DATETIME | |
| | flag_propose | VARCHAR(255) | flag saisi par le joueur |
| | est_valide | BOOLEAN | résultat : valide / invalide |
| APPARTENIR | date_adhesion | DATETIME | date à laquelle le joueur a rejoint son équipe |
| S_INSCRIRE | date_inscription | DATETIME | inscription d'une équipe à un événement |
| DISQUALIFIER | date_disqualification | DATETIME | |
| | motif | TEXT | |
| DEBLOQUER | date_deblocage | DATETIME | |

## 4. Des règles de gestion aux cardinalités

| Règle du sujet | Modélisation |
|---|---|
| Le pays est facultatif. | RESIDER : PARTICIPANT **0,1** – PAYS 0,N |
| Un participant est soit joueur, soit organisateur. | Spécialisation **XT** (exclusive et totale) |
| Un joueur appartient à 0 ou 1 équipe ; une équipe compte 1 à 5 membres. | APPARTENIR : JOUEUR **0,1** – EQUIPE **1,5** |
| Une équipe est créée par un seul joueur, son capitaine. | DIRIGER : EQUIPE **1,1** – JOUEUR 0,1 |
| Un événement est créé par un seul organisateur. | ORGANISER : EVENEMENT **1,1** – ORGANISATEUR 0,N |
| Une équipe s'inscrit à plusieurs événements, qui accueillent plusieurs équipes. | S_INSCRIRE : EQUIPE 0,N – EVENEMENT 0,N, avec la date |
| Un organisateur peut disqualifier une équipe d'un événement. | DISQUALIFIER (ternaire) + CIF |
| Un événement propose au moins une épreuve ; une épreuve appartient à un seul événement. | PROPOSER : EVENEMENT **1,N** – EPREUVE **1,1** |
| Une épreuve est créée par un organisateur. | CONCEVOIR : EPREUVE **1,1** – ORGANISATEUR 0,N |
| Une épreuve relève d'un domaine. | RELEVER : EPREUVE **1,1** – DOMAINE 0,N |
| Une épreuve a de 0 à plusieurs indices. | POSSEDER : EPREUVE **0,N** – INDICE 1,1 |
| Une équipe débloque des indices (avec la date). | DEBLOQUER : EQUIPE 0,N – INDICE 0,N |
| Un joueur peut tenter plusieurs fois la même épreuve. | SOUMISSION est une entité, reliée par EFFECTUER (joueur) et VISER (épreuve) |

## 5. Justification des choix de modélisation

### 5.1 Une spécialisation plutôt qu'un attribut `role`

Un simple attribut `role` dans PARTICIPANT ne permettrait pas de garantir que **seuls les joueurs** rejoignent une équipe et que **seuls les organisateurs** créent des événements ou des épreuves. La spécialisation rattache chaque association au bon sous-type : APPARTENIR, DIRIGER et EFFECTUER partent de JOUEUR ; ORGANISER, CONCEVOIR et DISQUALIFIER partent d'ORGANISATEUR. La règle est ainsi portée par la structure du modèle.

La contrainte **XT** traduit les deux conditions du sujet :
- **X (exclusion)** : un participant n'a qu'un seul rôle ;
- **T (totalité)** : tout participant est joueur ou organisateur.

Les attributs communs (pseudo, email, hash, dates, pays) restent dans PARTICIPANT, ce qui évite de les dupliquer.

### 5.2 SOUMISSION est une entité plutôt qu'une association JOUEUR–EPREUVE

Une association porteuse JOUEUR–EPREUVE aurait pour identifiant le couple (joueur, épreuve). Elle n'autoriserait donc **qu'une seule tentative** par joueur et par épreuve, alors que le sujet impose de pouvoir en conserver plusieurs. Faire de SOUMISSION une entité, avec son propre identifiant, permet d'enregistrer autant de tentatives que nécessaire, chacune avec sa date, son flag et son résultat. Cela permet aussi de dater précisément chaque validation, ce qui est indispensable pour départager les égalités au classement.

### 5.3 SOUMISSION est aussi reliée à EQUIPE (POUR_LE_COMPTE_DE)

On pourrait penser que l'équipe se déduit du joueur. Mais un joueur **peut changer d'équipe** au cours de l'année, et APPARTENIR ne stocke que son équipe actuelle. Sans ce lien, tous les points d'un joueur suivraient ce joueur dans sa nouvelle équipe, et les classements des événements passés seraient faussés. Ce lien n'est pas une redondance : il enregistre un fait historique, l'équipe pour laquelle le joueur a joué **au moment** de la soumission, qui ne se déduit d'aucune autre donnée.

### 5.4 DISQUALIFIER est une association ternaire avec une CIF

La disqualification met en jeu trois objets : une équipe, un événement et l'organisateur qui la prononce. Une association ternaire porteuse (date, motif) les relie tous les trois. La **CIF** (EQUIPE, EVENEMENT) → ORGANISATEUR garantit qu'une équipe n'est disqualifiée **qu'une seule fois** par événement, et par un seul organisateur. Mettre `date_disqualification` et `motif` directement dans S_INSCRIRE aurait créé des attributs vides pour la grande majorité des inscriptions, et ne permettrait pas de savoir quel organisateur a pris la décision.

### 5.5 DEBLOQUER est une association plutôt qu'une entité

Contrairement aux soumissions, une équipe ne débloque **qu'une seule fois** un indice donné. Le couple (équipe, indice) suffit donc comme identifiant : une association porteuse de `date_deblocage` est plus simple et empêche naturellement qu'un même indice soit payé deux fois.

### 5.6 DOMAINE et PAYS sont des entités plutôt que des attributs texte

Un attribut texte libre (« Crypto », « crypto », « Cryptographie »…) produirait des valeurs incohérentes et rendrait les regroupements faux. Une entité, identifiée par un nom unique, impose une liste de référence. Elle permet aussi d'ajouter facilement un domaine ou des informations sur un pays, sans modifier les autres tables.

### 5.7 La difficulté est un attribut à domaine fermé plutôt qu'une entité

La difficulté ne prend que trois valeurs fixes (*facile*, *moyen*, *difficile*) et ne porte aucune autre information. Un attribut à domaine restreint, traduit par une contrainte `CHECK` en partie 2, est suffisant. Une entité ajouterait une jointure sans rien apporter.

### 5.8 Le score et le classement ne sont pas stockés

Le score d'une équipe est **calculable** : on additionne les points des épreuves validées (chacune comptée une seule fois), puis on retire le coût des indices débloqués. Le stocker créerait une donnée dérivée, à recalculer à chaque soumission, avec un risque d'incohérence. Le score et le classement seront donc obtenus par des requêtes SQL (ou une vue) en partie 2. Pour départager les égalités, on prend la date de la dernière soumission valide ou du dernier déblocage qui a fixé le score ; ces dates sont toutes conservées.

### 5.9 Sécurité : empreintes de taille fixe

Ni le mot de passe ni le flag d'une épreuve ne sont stockés en clair. Seule leur empreinte est conservée, par exemple SHA-256 en hexadécimal, soit **64 caractères** : d'où `CHAR(64)`. Pour vérifier une soumission, on hache le flag proposé et on compare les deux empreintes. *Remarque :* dans une vraie plateforme, on hacherait les mots de passe avec un algorithme lent et salé (bcrypt, Argon2). La taille de la colonne serait alors adaptée, mais elle resterait fixe.

## 6. Respect de la 3FN

- **1FN :** tous les attributs sont **atomiques** et monovalués. Les informations qui auraient pu être multivaluées (plusieurs indices, plusieurs domaines, plusieurs soumissions) sont des entités séparées. Aucun attribut n'est une liste.
- **2FN :** chaque entité a un **identifiant composé d'un seul attribut** ; il ne peut donc pas y avoir de dépendance partielle. Pour les associations porteuses, l'attribut dépend bien de **toute** la clé :
  - `date_inscription` dépend du couple (équipe, événement) ;
  - `date_deblocage` dépend du couple (équipe, indice) ;
  - `date_adhesion` dépend du joueur (association 0,1).
- **3FN :** aucun attribut non-clé ne dépend d'un autre attribut non-clé.
  - `nom_pays` n'est pas dans PARTICIPANT : il dépend de `code_pays`, donc il est placé dans PAYS.
  - L'événement d'une soumission n'est pas stocké, car il se déduit de l'épreuve (EPREUVE → EVENEMENT).
  - Le score n'est pas stocké, car il se déduit des soumissions et des indices.
  - Le capitaine n'est pas un attribut texte : c'est un lien vers JOUEUR.
  - Le lien SOUMISSION → EQUIPE n'est pas une dépendance transitive : comme expliqué au § 5.3, `id_joueur` ne détermine pas l'équipe *au moment* de la soumission.

## 7. Règles non représentables dans le MCD

Ces règles du sujet ne peuvent pas être exprimées par des cardinalités. Elles seront implémentées en partie 2 (contraintes `CHECK`, `UNIQUE`, triggers ou requêtes) :

1. Un joueur ne peut soumettre que pour une épreuve d'un événement **auquel son équipe est inscrite**, et non disqualifiée.
2. Une soumission doit être faite **pendant** l'événement : `date_heure_debut ≤ date_heure ≤ date_heure_fin`.
3. L'équipe enregistrée dans POUR_LE_COMPTE_DE doit être l'équipe du joueur au moment de la soumission.
4. Une épreuve n'est comptée **qu'une seule fois** dans le score d'une équipe, même si plusieurs membres la valident (`DISTINCT` dans le calcul du score).
5. Une équipe compte **au maximum 5 membres**. La cardinalité 1,5 l'indique, mais il faudra un trigger pour l'imposer.
6. Le capitaine d'une équipe doit **en être membre**.
7. Une équipe disqualifiée **disparaît du classement** de l'événement (filtre dans la requête de classement).
8. Une équipe ne peut débloquer que les indices d'épreuves d'un événement auquel elle est inscrite.
9. Contraintes de domaine : `date_heure_debut < date_heure_fin`, `nb_points > 0`, `cout_points ≥ 0`, `difficulte ∈ {facile, moyen, difficile}`.

## 8. Améliorations apportées

En plus des règles demandées :

- **PAYS en entité de référence** : valeurs normalisées, et statistiques par pays possibles.
- **Traçabilité de l'équipe dans chaque soumission** : les classements historiques restent justes même si un joueur change d'équipe.
- **Traçabilité de l'organisateur qui disqualifie**, garantie par la CIF.
- **Date de création de l'équipe** : utile pour l'historique et l'administration.
- **Toutes les tentatives sont conservées**, y compris les flags invalides. On peut ainsi détecter des comportements suspects : force brute, partage de flags entre équipes.

## 9. Organisation du dépôt et du travail en binôme

```
ProjetDB-NaanaaYoussef-WrzonckiAlexis/
├── README.md          ← ce rapport
├── mcd_ctf.loo        ← MCD Looping
└── mcd_ctf.png        ← capture du MCD
```

**Répartition :**
- **Youssef NAANAA** : modélisation du MCD dans Looping, export de la capture, sections 2 à 4.
- **Alexis WRZONCKI** : justifications des choix de modélisation, 3FN et règles non représentables (sections 5 à 8).
- Relecture croisée des deux parties par les deux membres du binôme.

**Méthode de travail avec Git :**
- `git pull` avant chaque séance ;
- un commit par partie terminée, avec un message explicite ;
- `git push` à la fin de chaque séance ;
- chacun travaille sur ses propres fichiers ou sections, pour éviter les conflits.
