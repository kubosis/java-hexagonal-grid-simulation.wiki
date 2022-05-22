# Simulation world

## Biotopes

- Water

    - Only water entities (Fish, Shark) can live here.
    - sight bonus = 0

- Desert
    - sight bonus = 0
- Meadow
    - sight bonus = +2
    - most common tile biotope
- Forest
    - sight bonus = -2
- Mountain
    - sight bonus = +3

Sight bonus is additional number of tiles that are seen by entity occupying this tile.

## Entities

**Carnivores**

 <img src="uploads/29d7e4bcad7a5c1a3146927fc879d8dc/fox.png" alt="fox" width="48"/>
    - Fox: turns per move = 4, strength = 3, sight = 5
<br>

 <img src="uploads/77c0da637dd0984ac8dccc210d371f22/wolf.png" alt="wolf" width="48"/>
    - Wolf: turns per move = 3, strength = 4, sight = 5
<br>

 <img src="uploads/789984a710e202c2eb4eaf3282ed3ed7/bear.png" alt="bear" width="48"/>
    - Bear: turns per move = 4, strength = 7, sight = 4

<br>

 <img src="uploads/b3a1d981601404f857a7e77232b6e075/shark.png" alt="shark" width="48"/>
    - Shark: turns per move = 2, strength = 8, sight = 6

<br>

**Herbivores**

 <img src="uploads/c68c5658b73756bbb04dbd1cfd4c35be/rat.png" alt="rat" width="48"/>
    - Rat: turns per move = 3, strength = 0, sight = 4

<br>

 <img src="uploads/1f22a2b6a0e4eaf79db07a077ee6f2d9/chicken.png" alt="chicken" width="48"/>
    - Chicken: turns per move = 5, strength = 2, sight = 4

<br>

 <img src="uploads/68fc34150e4ea2e926c4d26a92f0d8f1/tortoise.png" alt="tortoise" width="48"/>
    - Tortoise: turns per move = 10, strength = 6, sight = 4

<br>

 <img src="uploads/54d1b75b8a2f88cf01a8a66b23313e78/gorilla.png" alt="gorilla" width="48"/>
    - Gorilla: turns per move = 6, strength = 4, sight = 7

<br>

 <img src="uploads/26c7a7f8714300307929cbf3fc83e65c/fish.png" alt="fish" width="48"/>
    - Fish: turns per move = 3, strength = 2, sight = 6

<br>

Attribute `turn per move` means after how many simulation turns will this entity move. The less this number the faster the entity.

