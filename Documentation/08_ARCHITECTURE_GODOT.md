# 08 — Architecture technique Godot

## 1. Principes

L'architecture doit rester simple au début, puis évoluer avec les besoins. Séparer les scènes, scripts, ressources et éléments artistiques. Éviter un unique script géant qui gère le menu, les combats, les civils et le réseau.

La version exacte de Godot doit être choisie au démarrage et notée dans le README. Ne pas changer de version au milieu du projet sans tester les scènes et scripts.

## 2. Arborescence proposée

```text
SYMLOS/
├── README.md
├── project.godot
├── Documentation/
├── Scenes/
│   ├── Main/
│   ├── Menus/
│   ├── Levels/
│   ├── Characters/
│   ├── Bosses/
│   ├── Civilians/
│   ├── UI/
│   └── Effects/
├── Scripts/
│   ├── Core/
│   ├── Player/
│   ├── Combat/
│   ├── AI/
│   ├── Mission/
│   ├── UI/
│   └── Network/
├── Resources/
│   ├── Characters/
│   ├── Bosses/
│   ├── Missions/
│   └── Settings/
├── Assets/
│   ├── Sprites/
│   ├── Animations/
│   ├── Audio/
│   ├── Fonts/
│   └── VFX/
└── Tests/
```

Cette arborescence est une proposition. Elle pourra être adaptée à la structure réelle du projet Godot.

## 3. Scènes principales à créer

- `Main.tscn` : point d'entrée.
- `MainMenu.tscn` : menu principal.
- `LevelTest.tscn` : première arène.
- `Player.tscn` : personnage contrôlé.
- `BossTest.tscn` : ennemi de test.
- `Civilian.tscn` : civil secourable.
- `HUD.tscn` : interface de mission.

## 4. Responsabilités des systèmes

- **GameManager :** état global et transitions.
- **MissionManager :** objectifs, réussite et échec.
- **CharacterController :** commandes et mouvement.
- **HealthComponent :** points de vie et dégâts.
- **CombatComponent :** attaques et impacts.
- **BossController :** états et comportements du boss.
- **CivilianController :** états de sauvetage.
- **HUDController :** affichage des données.
- **AudioManager :** lecture et réglages audio.

Créer ces composants seulement lorsque le prototype en a besoin. Garder chaque responsabilité limitée.

## 5. Ressources de données

Les statistiques des héros, paramètres des boss et objectifs des missions devraient être stockés dans des ressources ou données configurables. Cela permet d'équilibrer le jeu sans modifier toute la logique.

## 6. Signaux et communication

Utiliser les signaux Godot pour communiquer les événements utiles : santé modifiée, civil sauvé, boss vaincu, mission terminée. Éviter les dépendances circulaires entre scènes.

## 7. Performance

- limiter les objets physiques actifs ;
- réutiliser les effets temporaires si nécessaire ;
- éviter les traitements lourds à chaque image ;
- tester tôt sur appareil mobile ;
- réduire les particules et effets sur appareils modestes ;
- profiler avant d'optimiser au hasard.

## 8. Contrôle de version

Faire un commit après chaque étape stable. Ajouter un fichier `.gitignore` adapté à Godot et ne jamais envoyer de clés, mots de passe, jetons ou fichiers privés dans Git. Conserver les fichiers sources et ressources nécessaires, mais éviter les caches générés.
