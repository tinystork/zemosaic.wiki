
🚀 ZeMosaic – Guide de Démarrage Rapide
Bienvenue dans ZeMosaic ! Ce guide vous aide à lancer votre première mosaïque en quelques étapes simples.

![image](https://github.com/user-attachments/assets/9cf03743-40f4-4f77-b5fe-8bc3566d7928)


🌐 Langue (Language)
Sélectionnez votre langue préférée via le menu déroulant en haut à gauche de l'application.

![image](https://github.com/user-attachments/assets/4636b562-8363-4b07-ad54-5c1bb94b7cf0)


📁 Dossiers (Folders)
Dossier d'Entrée (Brutes)
Cliquez sur "Parcourir..." et sélectionnez le dossier principal contenant vos images FITS brutes. Les sous-dossiers sont pris en charge.

Dossier de Sortie
Cliquez sur "Parcourir Dossier Sortie" et choisissez un dossier où seront sauvegardés la mosaïque finale et les fichiers temporaires.

![image](https://github.com/user-attachments/assets/709e0ca7-1dfa-4d6d-bbc6-181872f0a875)


🔭 Configuration ASTAP
Chemin Exécutable ASTAP
Cliquez sur "Parcourir & Sauver", puis localisez le fichier astap.exe (ou l’équivalent sur votre système).
➜ Ce chemin est mémorisé pour les prochaines sessions.

Dossier Données ASTAP (G17/H17)
Cliquez sur "Parcourir & Sauver Données" et sélectionnez le dossier contenant les bases de données d'étoiles (ex : G17, H17).
➜ Ce chemin est également mémorisé.


🧠 Ces deux chemins sont indispensables pour que la résolution astrométrique fonctionne.

🧩 Paramètres Mosaïque & ASTAP
Pour une première utilisation, les valeurs par défaut sont un bon point de départ :

Rayon de Recherche : 3.0

Downsample : 2

Sensibilité : 100

Seuil Clustering : 0.5

![image](https://github.com/user-attachments/assets/ee0537f6-1159-4ac1-b757-2dec7a3409f1)


🧱 Options d’Empilement (Master Tuiles)

![image](https://github.com/user-attachments/assets/6f2a9e54-30ac-4559-97ef-56979ab4eb3b)


⚙️ Options de Performance
Threads de Traitement :
Laissez à 0 pour une détection automatique du nombre optimal.
(Vous pouvez le fixer manuellement si vous savez ce que vous faites.)

![image](https://github.com/user-attachments/assets/9f365918-f136-491e-92e3-dc83b304cea3)


🧬 Options d’Assemblage Final
Méthode d'Assemblage :

Reproject & Coadd → Haute mémoire, meilleure qualité

Incrémental → Moins gourmand en RAM pour grands jeux d'images

![image](https://github.com/user-attachments/assets/f41a7a1b-f811-4d8e-931f-6e7ca4a2f690)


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