# Bovis-Mètre — projet Android

## Option A : compiler dans le cloud (rien à installer)
1. Crée un dépôt GitHub (privé ou public) et envoie-y TOUT le contenu de ce dossier.
2. Onglet **Actions** > workflow **Build APK** > attends la fin (environ 5 min).
3. Télécharge l'artefact **bovis-metre-apk** (zip contenant `app-debug.apk`).
4. Copie l'APK sur ton téléphone et ouvre-le (autorise « installer des applis inconnues »).

## Option B : avec Android Studio
1. `npm install` puis `npx cap sync android`
2. `npx cap open android`
3. Menu **Build > Build APK(s)**, ou ▶ avec le téléphone branché (débogage USB activé).

## Modifier l'appli
Le code est dans `www/index.html`. Après chaque modification : `npx cap sync android`, puis recompile.
