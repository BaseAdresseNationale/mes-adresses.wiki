**mes-adresses** est l'interface graphique des communes pour gérer leurs BALs marche de pair avec **mes-adresses-api**

À la création d'une BAL, les adresses proviennent :
- soit avec la BAL de l'**api-depot**,
- soit l'assemblage de **ban-plateforme**,
- soit d'un fichier csv au format BAL téléversé. 

On peut demander une habilitation sur l'**api-depot** en passant par ProConnect ou en utilisant le courriel officiel de la commune.
Une fois habilité, on publie vers l'**api-depot**, ensuite un cron va détecter les modifications et les publier sur l'**api-depot**.