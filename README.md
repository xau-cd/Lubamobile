# Site de téléchargement Luba.ia (Firebase Hosting)

Structure à la racine : index.html, Luba.apk (à ajouter), version.json, firebase.json, assets/ (polices Inter ; les 3 images sont intégrées dans index.html)

## Publier une nouvelle version
1. Compiler l'APK release (même clé de signature à chaque fois) et le renommer Luba.apk, à la racine de ce dossier.
2. Générer version.json (le versionCode DOIT être celui de l'APK, et plus grand que le précédent) :
   python3 tools/make_version_json.py --code 2 --name 1.1.0 --apk https://lubamobile.web.app/Luba.apk --notes "Ce qui change" --out version.json
   (puis ajouter "releasedAt": "AAAA-MM-JJ" dans le fichier pour afficher la date)
3. firebase deploy --only hosting
Mise à jour obligatoire : mettre minVersionCode à la valeur du nouveau versionCode.
