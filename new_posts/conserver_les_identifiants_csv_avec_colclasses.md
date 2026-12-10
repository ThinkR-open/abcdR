---
title: "Conserver les zéros initiaux des identifiants avec read.csv et colClasses"
menu_order: 1
post_status: publish
taxonomy:
    category:
        - lecture de données
    post_tag:
        - CSV
        - lecture
---

# Conserver les zéros initiaux des identifiants avec read.csv et colClasses

Un identifiant n'est pas forcément un nombre. Deux codes tels que `001` et `1` peuvent désigner deux enregistrements différents. Lors de l'importation d'un CSV, `read.csv()` convertit par défaut les colonnes en fonction de leurs valeurs. Une colonne de codes composée uniquement de chiffres peut ainsi perdre ses zéros initiaux.

## Reproduire le problème

Téléchargez ce [fichier CSV fictif de trois lignes](https://spreadsheettoapp.ai/examples/csv-identifier-check.csv) dans votre répertoire de travail. Il contient trois identifiants distincts, `001`, `1` et `010`, ainsi que le nom et le statut de chaque site.

```r
fichier <- "csv-identifier-check.csv"
auto <- read.csv(fichier)

auto$ExternalID
# [1]  1  1 10
nrow(auto)
# [1] 3
length(unique(auto$ExternalID))
# [1] 2
```

Le nombre de lignes n'a pas changé. En revanche, deux formes d'identifiant sont devenues la même valeur lors de la conversion numérique. La colonne ne peut plus servir de clé unique.

## Choisir le type à l'importation

L'argument `colClasses` permet de préciser le type d'une colonne par son nom. Ici, on impose une chaîne de caractères pour l'identifiant, sans fixer le type de toutes les autres colonnes.

```r
sites <- read.csv(fichier,
                  colClasses = c(ExternalID = "character"))

sites$ExternalID
# [1] "001" "1"   "010"

stopifnot(nrow(sites) == 3L,
          anyDuplicated(sites$ExternalID) == 0L)
```

Si le fichier a déjà été importé en nombres, appliquer `as.character()` ensuite ne restitue pas les zéros perdus. Ajouter des zéros à toutes les valeurs ne permet pas non plus de distinguer `001` de `1` dans cet exemple. Il faut relire le fichier d'origine.

## Vérifier une correspondance entre deux tables

Supposons qu'une autre table contienne une information par identifiant. On vérifie d'abord que ses clés sont uniques, puis on utilise `match()` pour trouver la bonne information sans changer l'ordre de la première table.

```r
infos <- data.frame(
  ExternalID = c("010", "001", "1"),
  Groupe = c("C", "A", "B")
)

stopifnot(anyDuplicated(infos$ExternalID) == 0L)
position <- match(sites$ExternalID, infos$ExternalID)
stopifnot(!anyNA(position))
sites$Groupe <- infos$Groupe[position]

sites[c("ExternalID", "Groupe")]
#   ExternalID Groupe
# 1        001      A
# 2          1      B
# 3        010      C
```

Un fichier CSV ne mémorise pas les types des colonnes. Lors d'un export suivi d'une nouvelle importation, il faut donc appliquer de nouveau le contrat de type, et contrôler les identifiants et le nombre de lignes.

```r
write.csv(sites, "sites-export.csv", row.names = FALSE)
retour <- read.csv("sites-export.csv",
                   colClasses = c(ExternalID = "character"))

stopifnot(identical(retour$ExternalID, sites$ExternalID),
          identical(retour$Groupe, sites$Groupe))
```

Tous les exemples utilisent uniquement les fonctions de base de R. Les valeurs et les assertions ont été vérifiées sous R 4.6.0 (WebR) avec le fichier téléchargé. Cette méthode s'applique aussi aux codes postaux, références de produits ou numéros d'inventaire, lorsque leur forme textuelle a un sens.

*Proposition de Zuch Huang, développeur logiciel de Spreadsheet to App, qui héberge le fichier fictif. Codex a assisté la rédaction et l'exécution des vérifications.*
