# 07 — Interface et commandes tactiles

## 1. Principes

L'interface doit être lisible, peu encombrée et utilisable avec les pouces. Les boutons doivent être assez grands, espacés et configurables si possible. Les informations importantes ne doivent pas être cachées par les doigts.

## 2. Menu principal

Rubriques prévues :
- **Jouer :** choisir solo ou coop.
- **Personnages :** consulter et sélectionner les héros disponibles.
- **Paramètres :** audio, commandes, langue et options graphiques.
- **Crédits :** équipe, outils et remerciements.

La boutique ou les achats éventuels ne sont pas prioritaires pour le prototype.

## 3. HUD en mission

Afficher :
- barre de vie du joueur ;
- barre de vie du boss ;
- commandes tactiles ;
- indicateurs d'alliés hors écran ;
- indicateurs du boss hors écran ;
- nombre de civils sauvés, en danger ou perdus ;
- objectif principal ;
- recharge de la capacité spéciale.

Ne montrer que les informations nécessaires au moment présent.

## 4. Commandes envisagées

| Zone | Commande | Fonction |
|---|---|---|
| Bas gauche | Joystick virtuel | Déplacement |
| Bas droite | Saut | Saut avec hauteur variable |
| Bas droite | Attaque | Attaque principale |
| Bas droite | Spéciale | Capacité avec recharge |
| Zone de visée | Joystick ou direction | Orienter une attaque |

La disposition doit être testée sur plusieurs tailles d'écran et orientations.

## 5. Flèches de localisation

Lorsqu'un joueur ou le boss est hors écran, afficher un indicateur au bord de l'écran. Il doit pointer dans la bonne direction et ne pas masquer les boutons. Ajouter une distance uniquement si elle est utile et facile à lire.

## 6. Accessibilité et confort

Prévoir :
- réglage du volume ;
- réglage de la taille ou de la position des commandes si possible ;
- option pour réduire les secousses et effets ;
- contraste suffisant ;
- retour visuel en plus du son ;
- textes courts et lisibles.

## 7. Écrans de mission

Avant la mission : carte, menace et objectifs.  
Pendant la mission : HUD et alertes.  
Après la mission : résultat, civils sauvés, temps et progression.

## 8. Tests tactiles

Tester les commandes avec les deux mains, avec différentes tailles d'écran, et vérifier les appuis simultanés (par exemple déplacement + saut + attaque). Les zones tactiles ne doivent pas se chevaucher involontairement.
