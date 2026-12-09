# Régularité des TGV par liaison : quelles liaisons sont les moins ponctuelles, et pourquoi ?

## Auteurs
- NOM1 Prénom1
- NOM2 Prénom2

## Prérequis
- Un compte sur Onyxia (SSP Cloud) avec accès au stockage S3
- Un service Onyxia : *à compléter (ex. Jupyter Python / Spark)*
- Python 3.x, bibliothèques listées dans `src/requirements.txt`

## Jeu de données
| | |
|---|---|
| Nom | Régularité mensuelle TGV par liaisons (AQST) – SNCF Voyageurs |
| URL | https://www.data.gouv.fr/datasets/regularite-mensuelle-tgv-par-liaisons |
| Fichier | `regularite-mensuelle-tgv-aqst.csv` |
| Licence | ODbL (Open Database License) |
| Date de téléchargement | *à compléter (JJ/MM/AAAA)* |
| Taille | ~2,8 Mo *(à vérifier après téléchargement)* |

## Problématique
*À compléter (3 phrases max).*
Exemple : Quelles liaisons TGV ont eu la plus faible régularité sur la période couverte ? Pour ces liaisons, quelle cause de retard domine (infrastructure, matériel roulant, causes externes…) ? Le résultat est vérifié en recalculant un chiffre indépendamment.

## Chemins S3
- Bucket : `s3://<identifiant-onyxia>/`
- Données brutes : `s3://<identifiant-onyxia>/bigdata_project/raw/`
- Données traitées : `s3://<identifiant-onyxia>/bigdata_project/processed/`

## Reproduction
*À compléter au fur et à mesure.*
1. Cloner le dépôt : `git clone <url-du-depot>`
2. Télécharger les données brutes : *commande à ajouter*
3. Déposer sur S3 : *commande à ajouter*
4. Lancer le pipeline : *commande à ajouter*
5. Relancer en cas d'échec : *à décrire*
