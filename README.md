# Joue-la comme Kiki

Jeu de soirée pour le réveillon, sur téléphone. Les équipes devinent les réponses de Kiki.

**Adresse du jeu :** https://rwanne25.github.io/joue-la-comme-kiki/

## Comment on joue

1. Chaque équipe ouvre l'adresse sur **un téléphone**, écrit son nom (ex. « Papa - Maman »), prend une photo et touche **Rejoindre la partie**.
2. Kiki ouvre l'adresse sur son téléphone, coche **Je suis Kiki** et rejoint. C'est lui qui lance la partie et passe aux questions suivantes.
3. **6 dilemmes** : « Kiki, tu préfères… ». Chaque équipe choisit la réponse de Kiki. **1 point** si c'est la même.
4. **Question finale : la grille** (36 cases, sujet « Un Yop »). **3 points** sur la case de Kiki, **1 point** sur une case qui la touche par un côté.
5. **2 jokers par équipe**, une fois chacun, pas sur la dernière question et pas les deux sur la même question : **×2** et **×3**.
6. Révélations chacun son tour, puis Kiki dévoile. Classement après les questions 2, 4 et 6, puis à la fin.
7. **Kiki est hors classement** : il gagne le droit de piocher un cadeau si plus de la moitié des équipes répondent comme lui. Sur la grille, un cadeau par équipe placée sur sa case.

## Remettre la partie à zéro

La partie s'appelle `NOEL` et reste enregistrée. Pour en relancer une neuve : console Firebase, projet **joue-la-comme-kiki** > **Realtime Database** > onglet **Données**, survoler `rooms` et cliquer sur la corbeille.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | Le jeu (une seule page) |
| `firebase-config.js` | Configuration Firebase (la clé `apiKey` n'est pas secrète) |
| `database.rules.json` | Règles de sécurité de la base (déjà publiées dans Firebase) |
| `qrcode.js` | Génération de QR code |
| `img/` | Photos de Kiki |

Pour tester seul à plusieurs onglets, ajoutez `?test` à l'adresse : chaque onglet devient un joueur différent.
