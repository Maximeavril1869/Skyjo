# Architecture

Application web statique, sans compilation ni serveur : HTML + JavaScript « classique » (ni module ni framework), comme les autres jeux du même auteur. Tout l'état est dans le navigateur (`localStorage`). Aucune bibliothèque tierce.

## Fichiers

```
index.html            Écrans (accueil, partie, plateau), styles, modales (règles, scores, menu), salle d'attente et fin de manche
engine.js             Moteur pur : cartes, déroulement d'une manche, scores, ordinateur (3 niveaux). Testable sous Node
app.js                Interface : accueil, modes, mise en page, rendu, sauvegarde, logique du mode en ligne
en-ligne.js           Brique commune « En ligne » (copiée telle quelle dans les autres jeux) : connexion, parties, synchro
sw.js                 Service worker : cache hors ligne (réseau d'abord, cache en secours)
manifest.webmanifest, icons/    PWA
tests/engine.test.js            Tests du moteur (node --test)
tests/e2e/solo.py               Parcours navigateur (Playwright) : solo
tests/e2e/en_ligne.py           Deux appareils simulés, faux Supabase en mémoire
```

Ordre de chargement : `engine.js`, `en-ligne.js`, `app.js`.

## Moteur (`engine.js`)

Une manche est un objet JSON `R` (donc sauvegardable tel quel) :

```
grids[p]   12 cases { v, up, gone } ; indice = 3 × colonne + ligne (4 colonnes de 3)
deck, discard   pioche et défausse (le dessus = dernier élément)
turn, phase     'init' (chacun retourne 2 cartes) | 'draw' | 'place' | 'flip' | 'over'
hand, src       carte en main et origine ('deck' ou 'discard')
endedBy, remaining   joueur qui a fini la manche, tours restants aux autres
seen            nombre de cartes de chaque valeur déjà vues (pour l'ordinateur)
scores, doubled résultat de la manche
events/prevEvents    actions du tour en cours / du dernier tour terminé (affichage « dernier coup »)
```

Déroulement d'un tour : `takeDiscard` (puis `place` obligatoire) ou `drawDeck` (puis `place`, ou `discardDrawn` suivi de `flip`). `place`/`flip` terminent l'action : retrait des colonnes de trois cartes identiques visibles, détection de la fin de manche, passage au joueur suivant. `finishRound` retourne tout, calcule les scores et double celui de qui a fini sans être strictement le plus bas (s'il est positif).

Extension (`newRound(n, rng, ext)`, option `G.ext`) : `R.ext` active, `R.look[p]` = nombre de cartes que le joueur peut encore regarder, `c.k = 1` = carte cachée connue de son propriétaire. L'Étoile est codée `STAR = 20` et compte 0. `grant` donne le droit de regarder, `peek` regarde, `sameColumn` gère les Étoiles, `aiPeek` choisit la carte regardée par un ordinateur. Sans l'option, le moteur se comporte comme avant.

Ordinateur (`aiInit`, `aiTurn`) : il ne triche pas (il ne lit que les cartes visibles et le comptage `seen`).
- niveau 1 : règles simples, un quart de coups au hasard ;
- niveau 2 : choisit la meilleure pose selon l'espérance de gain, avec garde-fou avant de finir une manche à score élevé (`L2_FINISH_MAX`) ;
- niveau 3 : comme le 2, avec comptage des cartes restantes, bonus de préparation de colonnes et gestion fine de la fin de manche.

Force mesurée en duels (tests) : le normal gagne ~88 % des manches contre le débutant ; le fort ~62 % contre le normal.

## État de partie (`G`, sauvegardé sous `skyjo_partie_v1`)

```
mode          'solo' | 'online'
seats         [{ name, bot }]  bot = 0 pour un humain, sinon niveau 1 à 3 ; humains en premier
totals        totaux cumulés ; rounds : [{ s: scores, d: joueur doublé ou -1 }]
R, roundNo    manche courante
nextStarter   celui qui a fini la manche précédente (commence la suivante) ; -1 = plus forte somme initiale
view         siège affiché en bas (0 en solo, siège de l'appareil en ligne)
note, over    dernier coup décrit, partie terminée
```

`step()` est la boucle centrale : lance la manche quand tous ont retourné 2 cartes, comptabilise la fin de manche, sauvegarde, dessine, puis programme le coup de l'ordinateur (1 s).

## Écrans

| Écran | Mode | Contenu |
|---|---|---|
| `#home` | tous | mode, nombre d'ordinateurs, niveau, prénoms, reprise |
| `#game` | solo, en ligne | adversaires en miniature, pioche / défausse / main, ma grille |
| `#roundOver` | tous | scores de la manche, classement final |

Tailles de cartes calculées en JavaScript (`layout()` → `--cw`, `--mw`) selon l'écran et le nombre d'adversaires. Couleurs par valeur : −2/−1 indigo, 0 bleu ciel, 1–4 vert, 5–8 jaune, 9–12 rouge ; indices dans deux coins pour la lecture à l'envers.

## Mode en ligne

Fournisseur : Supabase (projet « plan-du-jour », table `parties`, accès réservé aux comptes connectés, inscriptions fermées). Requêtes `fetch` seulement, clé publique, aucune bibliothèque.

**`en-ligne.js` → `window.EnLigne`** : `login/logout`, `creer(jeu, etat, titre)`, `lire(id)`, `version(id)`, `ecrire(id, versionAttendue, etat, titre)` (renvoie la nouvelle version, ou `false` en cas de conflit), `liste(jeu)`, `supprimer(id)`, `surveiller(id, getVersion, onChange, onStatus)` (interroge la seule version toutes les 1,5 s, puis lit l'état si elle a changé). États de réseau : `ok`, `hors-ligne`, `auth`, `erreur`, `supprimee`. Identifiant de partie = code à 4 lettres sans I ni O. La session est stockée sous `foyer_session_v1` (partagée avec les autres jeux, même origine GitHub Pages).

**Concurrence optimiste** : chaque écriture est `PATCH … ?version=eq.N` ; si la version a changé, rien n'est écrit. Côté Skyjo, chaque coup est une **action rejouable** (`join`, `init`, `deck`, `take`, `place`, `flip`, `discard`, `bot`, `next`, `again`) appliquée par `applyAction`. `jouer(a)` l'applique tout de suite à l'écran et la met dans `ONL.pending` ; `flush()` tente l'écriture ; en cas de conflit elle relit l'état distant et **rejoue les actions en attente par-dessus** (un `join` est refusé si la partie est déjà complète). Hors ligne, les actions restent en attente et partent au retour du réseau.

**Rôles** : siège 0 = hôte, c'est lui qui joue les ordinateurs ; l'invité (siège 1) les ignore. Un humain ne peut agir que sur son tour (`humanTurn()` exige `R.turn === ME()`). Le siège de l'invité est un emplacement `wait` tant qu'il n'a pas rejoint. `G.online = {uids:[uid, uid|null], joined}` ; le siège de l'appareil est retrouvé par `seatFor` (table locale `skyjo_online_v1`, puis identifiant du compte).

**Cartes cachées** : l'état complet est dans la ligne ; l'interface masque les cartes face cachée des adversaires (pas de protection contre un joueur qui lirait le réseau, choix assumé).

**Plateau** (`#plateau`, `PL`, `plateauStart/plRender/plRemote/plStatus/plStop`) : affichage seul. Il lit la partie par son code et la surveille comme un joueur, mais n'a aucun siège, n'écrit jamais et ne rejoue aucune action. `plLayout()` règle `--mw` et `--plcw` selon l'écran. `goHome()` l'arrête et recharge la partie locale éventuelle.

**Bannière « Hors ligne »** (`#offbar`) : `navigator.onLine` ou échec réseau de la synchro ; ne bloque pas les touchers (`pointer-events:none`).

## Sauvegardes (localStorage)

| Clé | Contenu |
|---|---|
| `skyjo_partie_v1` | état `G` (reprise après fermeture) |
| `skyjo_prefs_v1` | mode, nombre d'ordinateurs, niveau, prénoms |
| `skyjo_online_v1` | partie en ligne → siège de cet appareil |
| `foyer_session_v1` | session de connexion (partagée entre les jeux) |

## Identité visuelle (6, 2026-11-29)

Palette « Néon » (mode sombre uniquement, iPhone et iPad Pro toujours en sombre).

| Rôle | Valeur |
|---|---|
| Fond | #12081F |
| Surfaces | #231238 / #2E1A4A |
| Bordures | #3A2260 |
| Texte | #F5EEFF |
| Texte secondaire | #B9A6D6 |
| Accent | #FF3EA5 |

Emplacement : bloc `:root` de `index.html` (`--sky1`, `--sun`, `--panel`…).
Polices : Avenir Next, titres Arial Rounded MT Bold (système iOS, rien n'est chargé depuis le réseau).

## Cache partagé entre applications

Toutes les applications du compte partagent la même origine GitHub Pages. `sw.js` ne doit donc effacer que ses propres anciens caches (préfixe `skyjo-v`), jamais ceux des autres.

## Tactile

Pas de zoom au double appui : style et garde dans le `<head>` de chaque page.
