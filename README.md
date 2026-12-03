# SYMLOS

> Jeu d'action coopératif en 2D : combats de boss, physique expressive et sauvetage de civils.

**Statut :** conception et préproduction.  
**Moteur envisagé :** Godot 2D.  
**Plateforme prioritaire :** mobile.  
**Format visé :** solo et coopération jusqu'à cinq joueurs (objectif à prototyper).

## Présentation

SYMLOS est un jeu d'action en arène dans lequel un ou plusieurs héros affrontent des menaces majeures dans des environnements interactifs. Les joueurs combattent, utilisent leurs capacités et protègent les civils présents sur la carte.

La victoire ne dépend pas uniquement de la défaite du boss : certaines missions demandent aussi de sauver un nombre minimal de civils ou de préserver des zones importantes.

## Piliers du projet

1. **Combat physique lisible** : impacts, recul, collisions et objets interactifs.
2. **Héros différents** : capacités et styles de jeu distincts.
3. **Sauvetage** : les civils constituent un objectif de mission.
4. **Coopération** : les joueurs se répartissent les priorités.
5. **Progression** : les missions introduisent progressivement de nouveaux défis.

## Documentation

| Document | Contenu |
|---|---|
| [01 — Concept](Documentation/01_CONCEPT.md) | Vision, objectifs et périmètre |
| [02 — Gameplay](Documentation/02_GAMEPLAY.md) | Boucle de jeu, mouvements et combat |
| [03 — Personnages](Documentation/03_PERSONNAGES.md) | Rôles, capacités et équilibrage |
| [04 — Boss et missions](Documentation/04_BOSS_MISSIONS.md) | Boss, phases et objectifs |
| [05 — Environnements](Documentation/05_ENVIRONNEMENTS.md) | Cartes, décors et destruction |
| [06 — Multijoueur](Documentation/06_MULTJOUEUR.md) | Coopération et réseau |
| [07 — Interface](Documentation/07_INTERFACE.md) | Menus, HUD et commandes tactiles |
| [08 — Architecture Godot](Documentation/08_ARCHITECTURE_GODOT.md) | Organisation technique |
| [09 — Plan A à Z](Documentation/09_PLAN_A_A_Z.md) | Étapes de production |
| [10 — Tests](Documentation/10_TESTS.md) | Qualité, bugs et performances |
| [11 — Direction artistique](Documentation/11_DIRECTION_ARTISTIQUE.md) | Visuel, animation et audio |
| [12 — Droits et publication](Documentation/12_DROITS_PUBLICATION.md) | Propriété intellectuelle et sortie |
| [13 — Backlog](Documentation/13_BACKLOG.md) | Liste des tâches et priorités |

## Démarrage conseillé

1. Installer Godot et noter précisément sa version.
2. Créer un projet 2D.
3. Construire une petite arène de test.
4. Programmer un héros avec déplacement et saut.
5. Ajouter une attaque simple et un ennemi de test.
6. Ajouter un civil et une condition de sauvetage.
7. Tester le prototype sur un téléphone.
8. Étendre le jeu seulement lorsque cette base est stable.

## État actuel

Ce dépôt contient le dossier de conception et le plan de production. Les scènes, scripts, graphismes, systèmes de combat et fonctions multijoueur restent à développer et à tester. Une idée documentée n'est pas encore une fonctionnalité réalisée.

## Licence et propriété intellectuelle

Les personnages, logos, noms et univers de franchises existantes peuvent être protégés. Pour distribuer SYMLOS publiquement ou commercialement, privilégier des créations originales ou obtenir les autorisations nécessaires. Voir [Droits et publication](Documentation/12_DROITS_PUBLICATION.md).
