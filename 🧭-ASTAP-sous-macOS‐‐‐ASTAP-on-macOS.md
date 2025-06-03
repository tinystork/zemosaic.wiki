🧭 ASTAP sous macOS / ASTAP on macOS

🇫🇷 Pour les utilisateurs macOS :

ZeMosaic nécessite le chemin vers l’exécutable réel d’ASTAP, et non le fichier .app.

Voici comment faire :

Téléchargez ASTAP depuis : https://www.hnsky.org/astap.htm

Une fois installé, indiquez ce chemin comme exécutable ASTAP dans ZeMosaic :

/Applications/astap.app/Contents/MacOS/astap

Pour le répertoire de données ASTAP, utilisez :

~/Library/Application Support/ASTAP

Cela devrait permettre à ZeMosaic d’utiliser ASTAP pour résoudre les WCS.

ℹ️ Note : Je ne dispose pas de machine macOS pour tester ce fonctionnement. Vos retours sont donc les bienvenus pour améliorer la compatibilité !

🇬🇧 For macOS users:
ZeMosaic requires the path to the actual ASTAP binary, not the .app bundle.

Here's what you need to do:

Download ASTAP from: https://www.hnsky.org/astap.htm

After installation, set this as the ASTAP executable path in ZeMosaic:

/Applications/astap.app/Contents/MacOS/astap
For the ASTAP data directory, use:

~/Library/Application Support/ASTAP

This should allow ZeMosaic to call ASTAP properly for WCS solving.

ℹ️ Note: I don't have access to a macOS machine to test this setup directly. Any feedback from Mac users is very welcome to help improve support!

