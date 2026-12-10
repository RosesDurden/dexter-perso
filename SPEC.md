# Cahier des charges — jeu web inspiré de Dexter: Slice of Life

Dec 11, 2026 · @Roses

## Contexte et intention

On construit un jeu web d'aventure et d'infiltration en 2D, inspiré de *Dexter: Slice of Life*. C'était le jeu Facebook sorti par Ecko|Code en octobre 2011, au lancement de la saison 6 de la série. Le joueur y menait la double vie d'un justicier : enquêter, traquer une cible, ne pas se faire prendre.

- **Titre de travail** : Le Code (provisoire).
- **Public** : adulte. Projet personnel, jouable dans le navigateur sur ordinateur.

### Ce qu'on garde du jeu d'origine

- La double vie : employé modèle de la police scientifique le jour, justicier la nuit.
- L'exploration en pointer-cliquer, la collecte d'indices et d'objets, des missions découpées en étapes.
- La traque furtive en temps réel d'une cible, neutralisée avec un sédatif.
- La voix intérieure du héros qui commente l'action, et une musique inquiétante.

### Ce qu'on corrige

Le jeu d'origine a été jugé confus et frustrant par la critique. On corrige chacun de ces défauts :

- **Plus d'énergie** : la jauge « Mask » se vidait après une dizaine de clics.
- **Furtivité lisible** : les règles de la traque étaient imprévisibles. Ici, le joueur comprend toujours pourquoi il a été vu.
- **Objectifs clairs, objets bien signalés** : fini les tâches alambiquées et les objets introuvables.
- **Une vraie histoire** par affaire, avec un début, une enquête et un dénouement.
- **Rien à acheter pour agir** : l'équipement se gagne en jouant.

### Propriété intellectuelle

Dexter est une franchise protégée. Le jeu garde le thème — un justicier à double vie, tenu par un code moral — mais le nom, la ville, les personnages, les affaires, les textes, les graphismes et les sons sont **entièrement originaux**. Aucun nom, aucune réplique, aucun visuel ni aucune musique de la série.

Sources : [Dexter Wiki](https://dexter.fandom.com/wiki/Dexter_Slice_of_Life) · [Gamezebo, critique](https://www.gamezebo.com/reviews/dexter-slice-of-life-review/) · [AOL, sortie du jeu](https://aol.com/news/2011-10-03-dexter-slice-of-life-facebook-game.html) · [GamesRadar](https://www.gamesradar.com/free-play-dexter-game-launches-facebook)

## Piliers, objectifs et anti-objectifs

Trois piliers guident chaque arbitrage, dans cet ordre de priorité :

1. **La double vie crée la tension.** Chaque heure passée à chasser est une heure où le héros ne fait pas bonne figure ; le joueur arbitre sans cesse entre les deux.
2. **La traque est lisible et tendue.** Le joueur voit ce que voient les autres et comprend toujours pourquoi il a été repéré.
3. **Le Code est la règle du jeu.** On ne frappe qu'un coupable dont la culpabilité est prouvée. Le jeu l'impose mécaniquement.

### Objectifs

- Chaque affaire se joue comme un petit polar : un dossier, une enquête, une traque, un dénouement.
- Une affaire se boucle en 20 à 30 minutes ; on peut s'arrêter à tout moment sans rien perdre.
- L'ambiance repose sur le contraste entre une ville ensoleillée et la noirceur intérieure du héros.

### Non-objectifs (hors périmètre de la v1)

- Multijoueur, fonctions sociales, invitations d'amis.
- Monde ouvert, 3D, doublage audio.
- Combat : le héros ne se bat pas, il évite d'être vu.

### Anti-objectifs (le jeu est raté s'il fait ça, même s'il fonctionne)

- Jauge d'énergie ou attente en temps réel pour pouvoir jouer.
- Violence graphique : ni gore, ni torture, ni mise à mort montrée. La conclusion d'une affaire se fait toujours en ellipse.
- Pouvoir s'en prendre à un innocent ou à un passant : c'est impossible, pas seulement pénalisé.
- Chasse au pixel : chercher au hasard l'objet sur lequel cliquer.
- Détection injuste : être repéré sans signal préalable ni explication.
- Achats intégrés, monnaie premium, publicité.

## Boucle de jeu

Une affaire se joue en alternant jour et nuit ; la jauge de soupçon relie les deux vies du héros.

&#91;embedded content: boucle d'une affaire · 5 étapes et la jauge de soupçon\]

La traque fait monter le soupçon et la façade le fait baisser. Le joueur doit donc s'arrêter de chasser pour paraître normal, et c'est là que naît la tension.

## Mécaniques détaillées

### Exploration

- Vue 2D de trois quarts, en tuiles. Déplacement en pointer-cliquer avec recherche de chemin : le héros marche réellement jusqu'au point cliqué.
- Les objets et personnages interactifs s'éclairent au survol. Une touche (ou un bouton) affiche d'un coup tous les éléments interactifs de la scène.
- Les lieux sont reliés par une carte de la ville. Changer de lieu prend du temps de jeu (voir « Rythme et progression »).
- Un objectif courant est toujours affiché, et le carnet d'enquête récapitule l'affaire en cours.

### Journée découpée en créneaux

- Chaque journée compte 4 créneaux : matin, après-midi, soirée, nuit.
- Le temps n'avance que lorsque le joueur termine une activité. Rien ne se passe en temps réel en dehors des séquences de traque.
- Le matin et l'après-midi, le héros est attendu au travail. Une absence fait monter le soupçon.

### Façade (la vie de jour)

- **Laboratoire** : mini-jeux d'analyse courts (empreintes, fibres, projections de sang stylisées dont on retrouve le point d'origine en traçant des trajectoires). Les réussir fait baisser le soupçon et donne parfois un indice sur une affaire.
- **Proches** : passer une soirée avec un proche fait baisser le soupçon et débloque des scènes de dialogue. Négliger trop longtemps un proche le fait monter.

### Enquête

- Chaque affaire commence par un dossier : un crime resté impuni et 2 à 3 suspects.
- Les indices viennent des lieux fouillés, des documents, des conversations et des analyses au labo.
- **Tableau de déduction** : le joueur relie les indices aux suspects. La preuve devient « irréfutable » quand 3 indices concordants, dont au moins un indice matériel, désignent le même suspect.
- La traque d'un suspect est impossible tant que sa culpabilité n'est pas irréfutable. Certaines affaires contiennent un faux coupable : s'acharner sur lui fait perdre du temps.

### Traque nocturne (furtivité)

- La cible et les témoins suivent des routines visibles et prévisibles (trajets en boucle, horaires).
- Les cônes de vision sont affichés. Les zones éclairées et sombres changent la distance de détection. Marcher vite fait du bruit, visualisé par un cercle.
- Des cachettes (voitures, buissons, recoins) rendent le héros invisible tant qu'il y reste.
- Chaque personnage a une jauge de détection qui se remplit progressivement, avec un « ? » puis un « ! » au-dessus de sa tête. Sortir du champ de vision avant le « ! » fait redescendre la jauge.
- Repéré par un témoin : le soupçon monte, la traque peut être reprise une autre nuit. Repéré par la cible : elle se méfie, ses routines changent pour la nuit suivante.
- **Neutraliser** : approcher la cible par derrière sans être vu et utiliser le sédatif.

### Conclusion d'une affaire

- Pendant l'enquête, le joueur choisit et prépare un lieu isolé (petite liste de préparatifs à cocher sur place).
- Après la neutralisation, une scène de confrontation dialoguée met la cible face à ses actes, puis un fondu au noir. Rien n'est montré.
- Une page s'ajoute au carnet noir du héros : c'est le trophée et le compteur de progression.

### Effacer les traces

- Après chaque traque, un court mini-jeu de nettoyage : zones à traiter et objets à emporter, sans limite de temps.
- Tout oubli laisse un indice que la police peut retrouver, ce qui fait monter le soupçon.

### Soupçon

- Jauge globale de 0 à 100, toujours visible.
- **Monte** : vu par un témoin, absence au travail, indice laissé derrière soi, proche négligé.
- **Baisse** : travail exemplaire au labo, temps passé avec les proches.
- **Paliers** : à 50, une enquêtrice commence à s'intéresser au héros (scènes dédiées). À 80, plus de patrouilles et de témoins la nuit. À 100, un interrogatoire dialogué à réussir ; en cas d'échec, on reprend au début de la journée.

## Rythme et progression, sans énergie

Ce qui remplace l'énergie, c'est **le temps de jeu** : il ne s'écoule que quand le joueur agit, jamais en temps réel. On peut jouer dix journées d'affilée ; la contrainte est de bien répartir ses créneaux entre façade et chasse.

| Levier | Rôle | Réglage de départ |
| --- | --- | --- |
| Créneaux par jour | Arbitrage permanent entre façade et chasse | 4 (matin, après-midi, soirée, nuit) |
| Coût des activités | Chaque choix a un prix en temps | Labo, fouille d'un lieu, soirée avec un proche : 1 créneau. Traque : la nuit entière |
| Déplacements | Rend la carte de la ville signifiante | Gratuits dans un même quartier, un demi-créneau entre deux quartiers |
| Soupçon | Punit la chasse effrénée | Voir les paliers dans « Mécaniques détaillées » |
| Délai d'une affaire | Donne une échéance sans chronomètre réel | La cible quitte la ville au bout de 5 journées de jeu ; l'affaire est alors échouée et rejouable |

### Compétences

Chaque affaire bouclée et chaque journée de façade réussie rapportent des points à répartir :

- **Discrétion** : moins de bruit en marchant vite, cônes de vision des autres légèrement réduits.
- **Sang-froid** : les jauges de détection se remplissent plus lentement.
- **Analyse** : mini-jeux du labo plus simples, indice bonus de temps en temps.

### Équipement

- Débloqué par l'histoire, jamais acheté : sédatif, gants, kit de nettoyage, outil de crochetage, appareil photo.
- Rien ne s'épuise de façon punitive : le sédatif est rechargé chaque nuit, une dose par traque.

## Univers, ton et personnages originaux

Le jeu se déroule à Baie-Soleil, une ville côtière fictive, chaude et lumineuse, dont la façade de carte postale cache des crimes restés impunis. Tous les noms ci-dessous sont des propositions, modifiables.

| Personnage | Rôle | Ce qu'il apporte au jeu |
| --- | --- | --- |
| Adrien Valmont | Héros, technicien de la police scientifique | Calme, méthodique, poli. Sa voix intérieure, pleine d'humour noir, commente tout |
| L'Autre | La pulsion qu'Adrien canalise, entendue comme une seconde voix | Pousse à agir vite ; le joueur choisit d'écouter ou non |
| Lucien Ferrand | Tuteur défunt d'Adrien, ancien juge | Auteur des trois Règles. Apparaît dans des souvenirs |
| Nora | Voisine et amie d'Adrien | Ancre dans la vie normale ; source de soirées qui font baisser le soupçon |
| Sami | Collègue du labo, bavard et attachant | Rumeurs du commissariat, indices glanés au café |
| Inès Castel | Lieutenante perspicace | Trouve Adrien trop calme ; incarne le soupçon quand il monte |

### Les trois Règles

1. Une preuve irréfutable, toujours.
2. Jamais un innocent.
3. Ne jamais se faire prendre.

Chaque règle correspond à une mécanique : le tableau de déduction, l'impossibilité de viser un innocent, la jauge de soupçon.

### Ton et direction artistique

- Thriller ensoleillé à l'humour noir. Le jeu ne glorifie pas la violence : il la tient hors champ et s'intéresse à la double vie.
- Avertissement « contenu pour adultes » au lancement.
- 2D illustrée en aplats : couleurs saturées et chaudes le jour, bleus nocturnes et néons la nuit. Le passage jour/nuit doit se sentir immédiatement.
- Graphismes provisoires en formes simples, remplaçables plus tard par de vraies illustrations sans toucher au code.

## Contenu du MVP

Le MVP contient un prologue et deux affaires, soit environ 1 h 30 de jeu. Chaque affaire introduit une nouvelle mécanique.

| Affaire | Cible | Lieux principaux | Mécanique introduite |
| --- | --- | --- | --- |
| Prologue — « La première page » | Un faux infirmier à domicile qui empoisonne des personnes âgées pour hériter | Appartement d'Adrien, labo, résidence pour seniors | Bases : déplacement, indices, sédatif, ellipse finale |
| Affaire 1 — « Marée basse » | Un plaisancier qui fait disparaître ses associés en mer | Port de plaisance, labo, bar du port | Routines des PNJ, cônes de vision, cachettes, nettoyage |
| Affaire 2 — « Deux visages » | Deux suspects, un seul coupable : un promoteur qui fait incendier des immeubles occupés | Quartier nocturne, chantier, labo | Faux coupable, tableau de déduction exigeant, lieutenante Castel et paliers de soupçon |

### Autres éléments du MVP

- 6 à 7 lieux au total, reliés par la carte de la ville.
- 3 mini-jeux de labo : empreintes, fibres, projections stylisées.
- 3 proches avec 3 scènes de soirée chacun.
- Musique d'ambiance en boucle distincte le jour et la nuit, et sons d'interface ; sons provisoires synthétisés en attendant mieux.

## Exigences techniques et architecture

Le jeu est une application web statique en TypeScript, sans serveur : tout tourne dans le navigateur.

| Sujet | Choix | Pourquoi |
| --- | --- | --- |
| Langage et outillage | TypeScript strict, Vite, ESLint, Prettier | Fiabilité, rechargement à chaud |
| Rendu | PixiJS v8 (WebGL) | Cartes en tuiles, éclairages jour/nuit, cônes de vision |
| Cartes des lieux | Éditeur Tiled, export JSON | On dessine les niveaux sans toucher au code |
| Déplacement | Recherche de chemin A\* sur la grille | Le héros marche réellement |
| Dialogues et scénario | Ink (moteur inkjs) | Dialogues à choix et conditions écrits dans des fichiers texte |
| Interface (carnet, tableau de déduction, menus) | HTML/CSS par-dessus le canvas | Plus simple pour du texte et des listes |
| Son | Howler.js ou Web Audio API | Ambiances en boucle, fondus jour/nuit |
| Validation des données et tests | Zod, Vitest | Données fiables, règles testées |

### Architecture

- **Logique de jeu pure**, séparée du rendu : temps et créneaux, soupçon, enquête et preuves, inventaire, routines et détection des PNJ.
- **Simulation à pas fixe et déterministe** pour la furtivité : même graine et mêmes actions donnent la même partie. On peut ainsi tester la détection automatiquement.
- **Données séparées** : affaires, indices, suspects, routines, équipement et réglages d'équilibrage dans des fichiers JSON ; dialogues dans des fichiers Ink.
- **Règle du Code dans le modèle** : l'action « neutraliser » n'existe que pour une cible dont la culpabilité est irréfutable. Ce n'est pas un simple bouton masqué dans l'interface.

### Sauvegarde et plateformes

- Sauvegarde automatique au début de chaque créneau, dans le stockage local du navigateur, avec schéma versionné.
- Trois emplacements de sauvegarde, export et import en fichier JSON.
- Ordinateur en priorité (souris et clavier) ; tablette tactile prise en charge.
- Build statique déployable sur n'importe quel hébergeur statique.
- Panneau de débogage en développement uniquement : changer de créneau, régler le soupçon, valider un indice, afficher les routines des PNJ.

## Phasage

Le projet avance en 5 phases. Chacune se termine par une version jouable, que le porteur du projet valide avant de passer à la suivante.

1. **Socle d'exploration** : chargement d'une carte Tiled, déplacement en pointer-cliquer avec recherche de chemin, caméra, objets interactifs, affichage de l'objectif, sauvegarde.
2. **Furtivité** : PNJ à routines, cônes de vision, lumière et ombre, bruit, cachettes, jauges de détection, sédatif, sur une carte de test. **Point de validation clé : la traque doit être claire et tendue.**
3. **Enquête et labo** : indices, carnet, tableau de déduction, règle de la preuve irréfutable, mini-jeux du labo.
4. **Double vie** : créneaux, carte de la ville, proches, jauge de soupçon et ses paliers, lieutenante Castel, interrogatoire.
5. **Contenu et finitions** : prologue et deux affaires, scènes de conclusion en ellipse, nettoyage, ambiances jour/nuit, sons, équilibrage.

## Critères d'acceptation

La v1 est terminée quand tous ces points sont vérifiés.

- [ ] Aucune jauge d'énergie ; le temps de jeu n'avance que par les actions du joueur.
- [ ] Des tests prouvent qu'il est impossible de neutraliser un personnage dont la culpabilité n'est pas irréfutable.
- [ ] Chaque détection est précédée d'un signal visible (« ? ») et s'explique par un cône de vision ou un cercle de bruit affiché.
- [ ] Même graine et mêmes actions donnent exactement la même traque (tests de déterminisme).
- [ ] Un objectif courant est affiché en permanence, et la touche d'affichage révèle tous les éléments interactifs.
- [ ] Aucune violence n'est montrée : toutes les conclusions se font en ellipse.
- [ ] Recharger une sauvegarde restaure exactement le créneau, le soupçon, l'enquête, l'inventaire et la position du héros.
- [ ] Le prologue et les deux affaires se jouent de bout en bout sans blocage.
- [ ] Affaires, indices, routines et dialogues se modifient dans les fichiers de données, sans toucher au code.
- [ ] Aucun nom, réplique, visuel ou son repris de la série ou du jeu d'origine.

## Consignes pour Claude Code

Lis tout le cahier des charges, propose un plan détaillé de la phase 1 et attends ma validation avant d'écrire du code.

### Méthode de travail

- Travaille phase par phase, dans l'ordre du phasage. Ne commence pas une phase sans mon feu vert.
- À la fin de chaque phase : lance les tests, lance le jeu en local, puis résume en quelques lignes ce qui fonctionne, ce qui reste et ce que je dois tester à la main.
- Écris d'abord les tests des règles (preuve, détection, soupçon, créneaux), puis le code qui les fait passer.
- Regroupe toutes les valeurs d'équilibrage dans un fichier de réglages unique et commenté.
- Textes du jeu en français, dans les fichiers de données et les fichiers Ink, jamais en dur dans le code.

### Non négociable

- Aucune mécanique d'attente ni d'énergie, même présentée comme optionnelle.
- Aucune violence montrée : les conclusions restent en ellipse.
- Aucun nom, personnage, réplique ni visuel de la série Dexter.

### Choix laissés à Claude Code

- Structure des dossiers et découpage en modules.
- Style des graphismes provisoires, dans le respect de la direction artistique.
- Valeurs d'équilibrage initiales, à condition qu'elles soient faciles à ajuster.
- Bibliothèque de son et implémentation de la recherche de chemin.

### À me demander plutôt que trancher seul

- Tout ajout ou retrait de mécanique par rapport à ce document.
- Toute dépendance payante ou tout service en ligne.
- Le scénario détaillé des affaires : propose-le-moi par écrit avant de l'intégrer.
