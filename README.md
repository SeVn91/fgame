# Terrain — Foot en ligne

Jeu de football 1 contre 1 dans le navigateur. Défie un ami avec un code de match ; les joueurs et le score sont synchronisés en temps réel avec Firebase Realtime Database. Fonctionne au clavier et sur mobile.

## Configuration Firebase

1. Crée un projet et une application Web dans la console Firebase.
2. Active **Authentication → Anonymous**.
3. Crée une **Realtime Database** et publie les règles du fichier `database.rules.json`.
4. Copie la configuration de l’application Web dans le bloc `config` de `index.html`.
5. Active l’hébergement du site avec GitHub Pages ou Firebase Hosting.

Le `apiKey` d’une application Firebase Web identifie le projet ; il ne remplace jamais les règles de sécurité. Ne publie aucune clé de compte de service.

Commandes : flèches ou ZQSD pour bouger, espace pour tirer. Sur téléphone, utilise la manette et le bouton TIRER.
