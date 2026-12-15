# XR Lab — TP4 Applications avancées

Prototype pédagogique composé de trois pages web indépendantes, plus une page d'accueil :

- `tp4_jumeau.html` — jumeau numérique en réalité augmentée avec marqueur Hiro et température simulée ;
- `tp4_ia.html` — détection d'objets COCO-SSD, seuil de confiance, décision sur cinq images et validation humaine ;
- `tp4_collab.html` — cube partagé entre un hôte et un client, avec propriété, refus explicite des commandes concurrentes et mesure de latence ;
- `index.html` — page d'accueil et navigation ;
- `print_marker.html` — page simple pour afficher et imprimer le marqueur de référence.

## 1. Lancer le projet

Le plus simple est de publier le dossier entier sur **GitHub Pages** :

1. Créez un dépôt GitHub, par exemple `tp-xr`.
2. Envoyez tous les fichiers et le dossier `assets/` à la racine du dépôt.
3. Dans **Settings → Pages**, choisissez la branche `main` et le dossier `/ (root)`.
4. Ouvrez l'URL HTTPS fournie par GitHub Pages, puis `tp4_jumeau.html`, `tp4_ia.html` ou `tp4_collab.html`.
5. Sur smartphone, autorisez l'accès à la caméra lorsque le navigateur le demande.

La caméra exige un contexte sécurisé : utilisez HTTPS (GitHub Pages convient) ou `localhost` pendant le développement. Ouvrir directement les fichiers avec `file://` ne convient pas pour les tests caméra.

### Test local sur ordinateur

Depuis le dossier du projet, lancez un serveur HTTP local :

```bash
python -m http.server 8000
```

Puis ouvrez `http://localhost:8000`. Pour tester les caméras des téléphones, préférez le déploiement HTTPS.

## 2. Marqueur Hiro

La page AR utilise `preset="hiro"` d'AR.js. Le fichier `assets/hiro-marker-reference.png` est une version nettoyée de l'image fournie avec le sujet. Il est conservé pour référence et peut être testé à l'impression, mais la capture d'origine contenait une étiquette d'édition : **si la détection n'est pas fiable, utilisez le marqueur officiel Hiro** :

<https://raw.githubusercontent.com/AR-js-org/AR.js/master/data/images/hiro.png>

Conseils du TP : imprimez le marqueur à au moins 8 cm de côté, posez-le à plat, gardez tout le carré dans le cadre, évitez les reflets et testez autour de 20–60 cm.

## 3. Utilisation des modules

### A — Jumeau numérique AR

- Ouvrez `tp4_jumeau.html` et autorisez la caméra arrière.
- Pointez vers le marqueur Hiro.
- La température est simulée autour de 60 °C.
- `Simuler panne` déclenche une dérive thermique ; les seuils sont 85 °C (alerte) et 100 °C (critique).
- `Couper réseau` arrête les nouvelles mesures ; après 3 secondes, la donnée est déclarée périmée.
- `Réinitialiser` remet le scénario à zéro.

Le modèle est volontairement simplifié : il démontre l'ancrage spatial et la fraîcheur des données, mais ne communique pas avec une machine ni un vrai capteur.

### C — IA et validation humaine

- Ouvrez `tp4_ia.html`, choisissez l'objet cible et démarrez la caméra.
- Le modèle COCO-SSD est téléchargé au premier lancement.
- Vert = confiance au-dessus du seuil ; orange pointillé = incertain ; sous la marge d'incertitude = ignoré.
- L'application valide automatiquement après cinq images sûres consécutives. En cas d'incertitude, le bouton de validation humaine apparaît.
- Arrêtez la caméra après le test.

Le flux caméra est analysé localement dans la page. Le modèle et les bibliothèques sont récupérés depuis des CDN publics, ce qui nécessite une connexion Internet.

### D — Collaboration à deux téléphones

1. Sur le téléphone 1, créez une session et partagez le code affiché.
2. Sur le téléphone 2, saisissez ce code puis rejoignez la session.
3. Prenez le contrôle du cube avant de changer sa couleur ou sa rotation.
4. Testez les demandes concurrentes : le serveur hôte refuse explicitement une commande envoyée par un utilisateur qui ne possède pas le cube.
5. Utilisez `Mesurer la latence` pour obtenir le temps aller-retour.

Le prototype utilise PeerJS et son service de signalisation public. Les deux téléphones ont besoin d'une connexion réseau. L'hôte détient l'état officiel ; après une déconnexion, le cube et ses changements restent côté hôte. Le client peut rejoindre à nouveau la session avec le même code.

## 4. Technologies

- A-Frame 1.7.1 pour la scène 3D ;
- AR.js 3.4.8 pour le suivi du marqueur Hiro ;
- TensorFlow.js 4.22.0 et COCO-SSD 2.2.3 pour la détection d'objets ;
- PeerJS 1.5.5 pour la connexion pair-à-pair via signalisation.

Les bibliothèques sont chargées depuis jsDelivr. Une connexion Internet est donc nécessaire au chargement initial.

## 5. Limites et précautions

- Les températures sont des données synthétiques : aucune mesure industrielle réelle n'est effectuée.
- COCO-SSD ne reconnaît qu'un ensemble limité de classes courantes ; l'éclairage, la distance et l'occlusion influencent les scores.
- Une reconnaissance par IA ne doit pas remplacer une vérification humaine pour une tâche sensible.
- La collaboration est un prototype à un seul client connecté par session. Une application de production demanderait authentification, reconnexion automatique, gestion multi-clients, validation des messages et chiffrement/contrôle des accès supplémentaires.
- Les essais de performance et d'utilisabilité doivent être mesurés sur les téléphones réels du groupe ; ne pas inventer les valeurs dans le compte rendu.

## 6. Fichiers

```text
TP4_XR_Project/
├── index.html
├── tp4_jumeau.html
├── tp4_ia.html
├── tp4_collab.html
├── README.md
└── assets/
    ├── style.css
    ├── hiro-marker-original.webp
    └── hiro-marker-reference.png
```
