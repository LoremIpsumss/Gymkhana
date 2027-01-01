# Gymkhana

Jeu de plateau à deux : reliez vos deux bords avant votre adversaire.

**[▶ Jouer en ligne](https://loremipsumss.github.io/Gymkhana/)**

| Partie | Carte des problèmes |
|---|---|
| ![Partie contre l'ordi](docs/partie.png) | ![Carte isométrique des problèmes](docs/carte.png) |

## Règles

- Les Rouges commencent. Chacun pose une pièce à son tour.
- Une pièce posée ne peut être ni recouverte ni déplacée.
- La première pièce de chaque joueur se pose contre son côté de départ, indiqué par les flèches de sa couleur.
- Le premier qui relie ses deux bords gagne.
- Chacun a 20 pièces. Si toutes sont posées sans vainqueur, la partie est nulle.

## Ce qu'on peut faire

- **Jouer** contre l'ordi (4 niveaux), à deux sur le même appareil, ou en ligne avec un code.
- **Résoudre des problèmes** : 40 étapes réparties dans 5 mondes.
- **Revoir une partie** coup par coup, avec une note pour chaque coup.
- **Débloquer des récompenses** : 10 skins de plateau et 10 décorations de profil.
- **Personnaliser** : 6 skins offerts, fonds d'écran, photo de profil, sons.
- **Adapter la qualité graphique** à l'appareil, par exemple un Chromebook.

## Récompenses

| Condition | Skin de plateau | Décoration de profil |
|---|---|---|
| 25 parties gagnées | Bronze | Bronze |
| 50 parties gagnées | Argent | Argent |
| 100 parties gagnées | Or | Or |
| 1000 parties gagnées | Diamant | Diamant |
| 2000 Elo contre l'ordi, en ligne ou aux problèmes | Arc-en-ciel | Arc-en-ciel |
| Monde de problèmes terminé | Prairie, Forêt, Désert, Glacier ou Volcan | celle du même monde |

Seules les parties contre l'ordi et en ligne comptent comme victoires. Le meilleur Elo atteint est retenu : une récompense gagnée le reste si l'Elo redescend.

## Navigation

```mermaid
flowchart LR
  J[Jouer] --> C[Choix du mode, du niveau et de la cadence]
  C --> P[Partie]
  P --> F[Fin de partie]
  F -->|Rejouer| P
  F -->|Revoir| R[Revue des coups]
  F -->|Accueil| J
  PB[Problèmes] --> M[Carte des mondes]
  M --> E[Problème]
  E --> M
  PR[Profil] --> CP[Comptes, Elo, photo, code de sauvegarde]
  RG[Réglages] --> SK[Skins, fond, qualité, sons]
```

## Lancer le jeu sur son ordinateur

Téléchargez `index.html` et ouvrez-le dans un navigateur. Il n'y a rien à installer. Seul le jeu en ligne a besoin d'Internet.

## Organisation du code

Tout est dans `index.html` : styles, page et code.

```mermaid
flowchart TB
  subgraph F[index.html]
    CSS[Styles et polices intégrées]
    HTML[Écrans, fenêtres et icônes]
    MOT["Script « moteur »<br>règles, ordinateur, problèmes"]
    UI["Script principal<br>affichage, comptes, jeu en ligne"]
  end
  UI -->|calculer| W[Web Workers]
  MOT -->|copié dans| W
  W -->|résultat| UI
  UI <--> LS[(localStorage)]
  UI <--> PJ[PeerJS]
```

- Le script `moteur` ne touche jamais à l'affichage. Les calculs lourds tournent dans des Web Workers, pour que la page ne se fige pas.
- Si le navigateur refuse les Workers, le même calcul est fait dans la page, par petites tranches.
- `maj()` redessine l'écran après chaque changement, et `aller()` change d'écran.

### Le plateau

Un coup est une position `{x, y}`, avec `x` et `y` de 1 à 9 et `x + y` pair. La partie est la liste `coups` : les coups d'indice pair sont aux Rouges, les autres aux Blancs. `lien(x, y, joueur)` donne les deux plots reliés par une pièce, et `cherche(joueur)` renvoie le chemin gagnant s'il existe.

### Un coup contre l'ordi

```mermaid
sequenceDiagram
  actor J as Joueur
  participant P as Page
  participant W as Web Workers
  J->>P: pose une pièce
  P->>P: vérifie la victoire
  P->>W: analyser (avantage et note du coup)
  P->>W: choisirCoup (niveau)
  W-->>P: avantage et note
  W-->>P: coup de l'ordi
  P->>J: affiche la réponse
```

| Niveau | Elo | Méthode |
|---|---|---|
| Facile | 600 | regarde surtout ses propres liaisons, avec beaucoup de hasard |
| Moyen | 1000 | compare les deux camps, avec un peu de hasard |
| Difficile | 1400 | étudie aussi la réponse adverse à ses 8 meilleurs coups |
| Impossible | 2500 | cherche les coups qui assurent la victoire |

À tous les niveaux, l'ordi tire au sort entre des coups de valeur proche : refaire les mêmes coups ne donne pas la même partie.

L'évaluation voit le plateau comme un circuit électrique : plus le courant passe entre deux bords, mieux le joueur est placé.

### Un problème

```mermaid
stateDiagram-v2
  [*] --> Préparation
  Préparation --> Recherche
  Recherche --> Réussi: bon coup
  Recherche --> Raté: mauvais coup
  Raté --> Recherche: réessayer
  Raté --> Préparation: problème suivant
  Réussi --> Préparation: problème suivant
  Réussi --> Carte: étape terminée
  Carte --> Préparation
```

- Il y a trois objectifs : gagner en un coup, bloquer une menace, ou trouver le seul coup qui assure la victoire.
- Le jeu n'annonce pas l'objectif. La solution et son explication n'apparaissent qu'une fois le bon coup trouvé.
- Avec un indice, une réussite compte pour l'étape mais ne rapporte pas d'Elo.
- Un réessai ne change ni l'Elo ni la progression.

### Le jeu en ligne

```mermaid
sequenceDiagram
  participant A as Hôte
  participant S as Serveur PeerJS
  participant B as Invité
  A->>S: crée une partie avec un code
  Note over A,B: l'hôte donne le code à son adversaire
  B->>S: rejoint avec le code
  S-->>A: mise en relation
  A->>B: cadence et état de départ
  A->>B: couleur tirée au sort
  A<<->>B: coups, chat et pendules, sans passer par un serveur du jeu
```

Quand le jeu est ouvert comme artifact Claude, il utilise à la place la base partagée de Claude (`window.claude`).

## Données enregistrées

Tout reste dans le navigateur (`localStorage`) :

| Clé | Contenu |
|---|---|
| `gymkhana-comptes` | comptes : Elo, record, victoires, progression, série, photo, skin, décoration |
| `gymkhana-nom` | compte ouvert |
| `gymkhana-admin` | clé du compte de test, effacée à la déconnexion |
| `gymkhana-fond` | fond d'écran |
| `gymkhana-choix` | derniers réglages de partie |
| `gymkhana-son` | sons activés ou non |
| `gymkhana-qualite`, `gymkhana-qualite-auto` | qualité graphique |
| `gymkhana-regles` | message de première visite déjà vu |

Pour changer d'appareil : **Profil → Code de sauvegarde → Créer mon code**, puis **Restaurer** sur l'autre. La photo n'est pas incluse. En ligne, l'adversaire voit votre pseudo, votre Elo et votre photo.

## Ajouter un skin

Ajoutez une entrée à l'objet `SKINS` ; elle apparaît toute seule dans les réglages.

```js
ocean: {nom: 'Océan', plateau: '#0b2a3a', rouge: '#ff5a4d', blanc: '#f2fbff',
        piece: '#3d6f86', or: '#ffd166', plots: {R: 'rond', B: 'carre'}},
```

- `plots` accepte `carre`, `rond`, `losange` ou `croix`.
- `or` doit rester clair, car il porte du texte sombre.
- Options : `texture`, `bout: 'round'`, `lueur`, `motif`, `net`, `surRouge`.

## Publier une modification

```mermaid
flowchart LR
  B[Nouvelle branche] --> P[Pull request] --> M[Fusion dans main] --> G[GitHub Pages] --> S[Site à jour]
```

GitHub Pages publie la branche `main`. Le site se met à jour quelques minutes après la fusion.

## Crédits

- Polices [Lilita One](https://fonts.google.com/specimen/Lilita+One) et [Nunito](https://fonts.google.com/specimen/Nunito), sous licence SIL Open Font License 1.1.
- Jeu en ligne : [PeerJS](https://peerjs.com/).
