# Serpent

Jeu Snake en HTML/JavaScript : aucun outil à installer pour le faire tourner.

## 1. Héberger sur GitHub
1. Crée un dépôt public sur github.com (ex. `serpent`).
2. Envoie tout le contenu de ce dossier, y compris `.github/workflows/build-apk.yml`
   (si le dossier caché pose problème : *Add file > Create new file*, tape
   `.github/workflows/build-apk.yml` comme nom, puis colle le contenu).
3. *Settings > Pages > Build and deployment* : source **Deploy from a branch**,
   branche **main**, dossier **/ (root)**.
4. Après ~1 minute, le jeu est jouable sur `https://TON-PSEUDO.github.io/serpent/`.

## 2. Générer l'APK
Chaque envoi sur `main` lance la construction automatiquement.
1. Onglet **Actions** du dépôt > dernier run « Construire l'APK ».
2. En bas de la page du run, section **Artifacts** : télécharge `serpent-apk` (un .zip contenant `app-debug.apk`).
3. Copie `app-debug.apk` sur le téléphone, ouvre-le et autorise l'installation depuis cette source.

L'APK contient le jeu en local : il fonctionne sans internet.

## Variante sans code
Une fois le site en ligne, colle son adresse sur https://www.pwabuilder.com et choisis « Package for stores > Android ».
