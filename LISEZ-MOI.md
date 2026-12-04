# Steampunk : Traveler's Chronicles — version Windows

Jeu de Shuu Corp. Chaque push sur `main` avec une nouvelle version dans `package.json` construit
`Steampunk-TC-Setup-X.Y.Z.exe` et le publie dans **Releases** (3 à 5 min).

## Publier une mise à jour
1. Remplace `game/index.html` par la nouvelle version du jeu.
2. `npm run release` (ou monte `version` dans `package.json`, commit, push).
3. Les joueurs la reçoivent au prochain lancement (ou sous 30 min) : « Redémarrer maintenant ».

## Détails
- **F9** : chercher une mise à jour. **F11** : plein écran.
- Les sauvegardes sont dans le profil Windows et survivent aux mises à jour.
- Le .exe n'est pas signé : SmartScreen dira « éditeur inconnu » (Plus d'infos → Exécuter quand même).
