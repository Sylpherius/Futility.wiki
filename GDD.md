## Game Design
### Objective
Survive as long as possible. Two objects will fall down and it is your goal to press the right button to make them move up, avoiding the ground.

### Gameplay Mechanics
This game uses basic physics and 4 buttons. There are two objects (currently) that will fall down, and they show one of 4 colors each. The buttons will have corresponding colors, and the correct color must be tapped in order to give the objects an upwards boost. If a color is pressed that neither object has, then it is game over. The objects will change color randomly each time the correct color is pressed respectively.

### Level Design
There is only one level in this game, as the main point is to survive as long as possible.

## Technical
### Scenes
* Main Menu
* Gameplay

### Controls/Input
* Tap-based controls
  * Tap the correct button to boost the object up

### Classes/CCBs
* Scenes
  * Main Menu
  * Gameplay
* Nodes/Sprites
  * Fuzz


## MVP Milestones
### Week 4 (7/13 - 7/17/2015)
* Add a simple tutorial
* Turn the fuzz'(objects) into saplings when they hit the ground
* Add in separate highscores for different game difficulties
* Fix gameplay mechanics after the 2x -> 4x switch

### Week 5 (7/20 - 7/14/2015) 
* Try to fix some visual issues when switching between devices
* Improve the UI
* Give it to random people to test (most likely improve tutorial)

### Week 6 (7/27 - 7/31/2015)
* Add settings to stop music
* Improve transitions between scenes
* Implement other modes?
* Get more user input

### Week 7 (8/3 - 8/7/2015) 
* Maybe refine the fuzz itself through animations or better graphics
* Perhaps add in some ambient background things for the gameplay (wind, rain, etc?)

### Week 8 (8/10 - 8/14/2015)
* Add a shop to add customizations to the fuzz' or the background