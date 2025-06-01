
🚀 ZeMosaic – Guide de Démarrage Rapide
Bienvenue dans ZeMosaic ! Ce guide vous aide à lancer votre première mosaïque en quelques étapes simples.
![image](https://github.com/user-attachments/assets/0cd76e3f-f212-45ef-a77d-a3995d496243)

🌐 Langue (Language)
Sélectionnez votre langue préférée via le menu déroulant en haut à gauche de l'application.

![image](https://github.com/user-attachments/assets/4636b562-8363-4b07-ad54-5c1bb94b7cf0)


📁 Dossiers (Folders)
Dossier d'Entrée (Brutes)
Cliquez sur "Parcourir..." et sélectionnez le dossier principal contenant vos images FITS brutes. Les sous-dossiers sont pris en charge.

Dossier de Sortie
Cliquez sur "Parcourir Dossier Sortie" et choisissez un dossier où seront sauvegardés la mosaïque finale et les fichiers temporaires.

![image](https://github.com/user-attachments/assets/e7fad160-f9bc-4b3f-9663-2d3ce17a53e1)


🔭 Configuration ASTAP
Chemin Exécutable ASTAP
Cliquez sur "Parcourir & Sauver", puis localisez le fichier astap.exe (ou l’équivalent sur votre système).
➜ Ce chemin est mémorisé pour les prochaines sessions.

Dossier Données ASTAP (G17/H17)
Cliquez sur "Parcourir & Sauver Données" et sélectionnez le dossier contenant les bases de données d'étoiles (ex : G17, H17).
➜ Ce chemin est également mémorisé.

![image](https://github.com/user-attachments/assets/a70c5477-8145-47fe-9b70-d9def7a3eda6)


🧠 Ces deux chemins sont indispensables pour que la résolution astrométrique fonctionne.

🧩 Paramètres Mosaïque & ASTAP
Pour une première utilisation, les valeurs par défaut sont un bon point de départ :

Rayon de Recherche : 3.0

Downsample : 2

Sensibilité : 100

Seuil Clustering : 0.5

🧱 Options d’Empilement (Master Tuiles)

![image](https://github.com/user-attachments/assets/d549262f-a192-4359-8beb-c7ed149ea2a1)


⚙️ Options de Performance
Threads de Traitement :
Laissez à 0 pour une détection automatique du nombre optimal.
(Vous pouvez le fixer manuellement si vous savez ce que vous faites.)

🧬 Options d’Assemblage Final
Méthode d'Assemblage :

Reproject & Coadd → Haute mémoire, meilleure qualité

Incrémental → Moins gourmand en RAM pour grands jeux d'images

![image](https://github.com/user-attachments/assets/ffe55429-21ea-43ea-b445-6be98027fa58)


▶️ Lancer le Traitement
Cliquez sur "Lancer la Mosaïque Hiérarchique"

Soyez patient : le traitement dépend du nombre d’images et de la puissance de votre machine.

Vous verrez la progression et les logs en bas de la fenêtre.

✅ Résultat
À la fin, vous trouverez :

La mosaïque finale (au format .FITS)

Une image PNG d’aperçu

Le fichier .FITS nécessite un étirement d’histogramme via un logiciel astro pour révéler tous les détails.

🎉 Bonne mosaïque !