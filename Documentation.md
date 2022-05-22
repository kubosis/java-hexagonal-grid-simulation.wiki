## Classes

#### - Model

The main class of the application. Makes every computation of every entity movement. Generates Board (via board constructor). etc.
parameters of model:
 * entities - array list of all entities on board.
 * board - the simulation world.
 * entity counter - counter of entities.

#### - Board, Tile classes and Biotope enum

Those classes together make a framework that can hold the simulation world. It is represented as hexagonal grid. 

*Generation of board* - board is pseudogenerated. First are choosed tiles where every biotope will start from and then the biotopes spread from them.

Parameters of Board class:
 * Tiles are stored in the Tile[][] tiles array.
 * The size of board is stored in rows and cols.
 * The class board is a singleton class

Parameters of Tile class:
 *  biotope: element of enum biotope 
 *  row, col = position on board in offset coordinates
 *  food = is food on this tile?
 *  entity = the entity on this tile

Parameters of Biotope enum:
 *  sight bonus = entities can see as far as (their sight + sight bonus of tile they are on)
 *  id = identification number
 *  image = image that will be rendered by GUI
 *  food image path = each biotope has its own food image that is rendered in case of food on the tile

#### - Entity, Carnivore, Herbivore classes and Species enum

Those classes together form a framework for work with entities. Class Entity is abstract. Classes Carnivore and Herbivore extend class entity. Their main aim is that both Carnivorous and Herbivorous entities have different movement strategies (more in section Entity movement).

Parameters of Entity class:
 *  specie = enum with more parameters of entity 
 *  hunger = int, every move it is incremented. When hunger >= MAX_HUNGER, the entity dies
 *  age = int, incremented every move, when age >= MAX_AGE, the entity dies
 *  x,y = position of entity on board
 *  alive = is this entity alive?

Parameters of Species enum:
 *  - turnsForMove = number of turns after which the entity move
 *  - strength = the strength of entity - stronger entities can eat weaker ones
 *  - sight = how far does this entity see
 *  - name - string name of the entity for control prints
 *  - carnivorous - is this entity carnivorous?
 *  - MAX_AGE
 *  - MAX_HUNGER
 *  - inWater - is this entity in water?
 *  - image - image of this entity for gui rendering

#### GUI classes - Window, Launcher, HexGrid and other 

Launcher is the first thing user sees when starting the application. Window class is the main gui class and HexGrid class is a class that can render board.

#### CoordinatesEngine and Cube class

Those classes are made for conversions between offset axial and cube coordinates of hexagonal board. They are crucial for entity movement. More about how does it work in section coordinates.

## Coordinates 

There are few known coordinate systems for hexagonal grid. Namely offset, cube and axial. All of them have their pros and cons.

As a main coordinate system we use offset coordinates because they are ebst for storing the grid in memory. But for other operations we use axial or cube coordinates (eg. for distance computing or for getting neighbours).

The differences between thowse coordinate systems are shown in pictures below:

![image](uploads/907771bdf68383815c0043b064612dc6/image.png)
Offset coordinates

![image](uploads/c36e67722b45c98ec7ac62bb8436c8b0/image.png)
Cube coordinates

![image](uploads/a380020a08a419bb4db421e9d30b0269/image.png)
Axial coordinates

## Entity movement

Each entity has a parameter of sight. First we get all the tiles that are in distance lesser or the same as (sight of entity + sight bonus of tile it is on). Then if the entity is hungry, we search for nearest food. And the we find best move (out of neighbour tiles). 

Hunger of entities - carnivores are hunry, when their parameter hunger exceeds MAX_HUNGER / 2. Herbivores are hungry always.

Carnivores eat weaker entities (can be herbivorous or carnivorous). Herbivores eat generated food.

## Class diagram

![image](uploads/efca13d5745382e598137a6db65615dc/image.png)



