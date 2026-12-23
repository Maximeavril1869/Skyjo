# Skyjo

Skyjo en application web (PWA) pour iPad : 2 à 8 joueurs, avec ordinateur à trois niveaux. Deux modes : contre l'ordinateur, et en ligne (débutant, normal, fort).

## Modes

- **Contre l'ordinateur** : toi + 1 à 7 adversaires.

- **En ligne, chacun son appareil** : deux humains au maximum, chacun sur son appareil (iPhone, iPad, téléphone Android…), plus 0 à 6 ordinateurs pour compléter la table. Il faut un compte (le même que pour les autres applications) ; on crée une partie, on reçoit un code à 4 lettres, l'autre joueur le tape. Les mains cachées sont masquées à l'écran mais présentes dans les données : le jeu repose sur la confiance entre les deux joueurs.
- **Plateau (iPad posé au milieu)** : dans l'accueil, en mode En ligne, taper le code de la partie puis « Afficher en plateau ». L'écran montre les grilles de tous, la pioche, la défausse et le tour en cours, sans y jouer ; chaque joueur joue sur son téléphone. Le plateau n'occupe aucun siège et ne compte pas parmi les deux humains.

## Règles (officielles)

150 cartes (−2 ×5, −1 ×10, 0 ×15, 1 à 12 ×10), 12 cartes par joueur en 4 colonnes de 3. Trois cartes identiques visibles dans une colonne : la colonne est retirée. La manche s'arrête quand un joueur n'a plus de carte cachée (les autres jouent un dernier tour) ; qui a fini sans avoir le score strictement le plus bas voit son score doublé s'il est positif. La partie s'arrête quand un total atteint 100 : le plus bas gagne.

## Extension (option de l'accueil)

Quand elle est activée, 14 cartes s'ajoutent (164 au total) : une carte −4, dix cartes 13 et trois Étoiles ★.

- **Étoile** : vaut 0 et remplace n'importe quelle valeur pour compléter une colonne de trois cartes identiques.
- **13** : la retourner donne le droit de regarder en secret une de ses propres cartes cachées. La carte regardée reste cachée pour les autres et s'affiche en transparence chez toi.

Choix fait ici : le 13 donne ce droit quand on le **retourne** dans sa grille (y compris au début de la manche), pas quand on l'y pose depuis la pioche ou la défausse.

## Installer sur l'iPad

Ouvrir l'adresse GitHub Pages dans Safari, puis Partager → « Sur l'écran d'accueil ». Fonctionne ensuite hors ligne.

## Développement

```
node --test tests/engine.test.js     # moteur et niveaux de l'ordinateur
python3 -m http.server 8123          # puis : python3 tests/e2e/solo.py solo 3
python3 tests/e2e/en_ligne.py        # deux appareils simulés + faux serveur Supabase (52 vérifications)
```

Voir `ARCHITECTURE.md` (structure) et `CARNET_DE_BORD.md` (historique et suite).

## Licence

Tous droits réservés © Maximeavril1869. Code publié pour consultation uniquement ; toute réutilisation exige l'autorisation écrite de l'auteur. Voir le fichier `LICENSE`.
