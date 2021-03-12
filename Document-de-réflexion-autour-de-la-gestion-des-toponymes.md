# Introduction
Ce document a pour objectif de préparer une meilleure gestion des toponymes dans les Bases Adresses Locales. 

Les évolutions envisagées faciliteront la création et l'attribution des toponymes dans l'éditeur de Base Adresse Locale "Mes Adresses". De plus, elles permettront de prendre en compte le champ `lieudit_complement_nom` à l'import et à l'export des fichiers au format BAL.

## Modification des collections :
### Numéro
- _bal
- commune
- voie
- numero
- suffixe
- comment
- positions
- toponyme (nouveau)

### Toponyme (nouveau)
- nom
- positions

------------

## Stratégie de conversion

### Migration
- `voie.positions` -> Création d'un Toponyme 
- `voie.complement` -> Création d'un Toponyme et assignation de tous les numéros des voies qui y possèdent le complément.

### Import
- Adresse avec numéro 9999 -> Création de Toponyme avec pour nom celui du champ voie et la position indiquée
- Adresse avec le champ `lieudit_complement_nom` -> Création d'un Toponyme et assignation de ce toponyme à chaque numéro avec le champ `lieudit_complement_nom` correspondant

### Export
- Toponyme sans numéro associé -> Création d'une adresse `numéro: 9999, voie: {toponyme.nom}`
- Les numéros liés à un toponyme -> le nom toponyme sera indiqué dans `lieudit_complement_nom`
