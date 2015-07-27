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
  * Tutorial
  * Settings
* Nodes/Sprites
  * Fuzz
  * Sapling
  * Mushroom


## MVP Milestones
### Week 4 
* Add a simple tutorial
* Turn the fuzz'(objects) into saplings when they hit the ground
* Add in separate highscores for different game difficulties
* Fix gameplay mechanics after the 2x -> 4x switch
* Performance Review

### Week 5
* Polish the tutorial
* Work on multiple resolution issues (iPhone vs iPad)
* Improve the UX
  * Button Layout
  * GFX
* Playtesting / Feedback

### Week 6 
* Expand game modes (WIP)
* Add settings to stop music
* Improve the "second chance" feature
* Polish potentially "damaged" art assets
* Improve transitions between scenes
* Perhaps add in some ambient background things for the gameplay (wind, rain, etc?)
* Playtesting / Feedback

### Week 7
* Polish
  * Refine the fuzz itself through animations or better graphics
* Add a shop to add customizations to the fuzz' or the background
* Game Icon
* Look into IAP

### Week 8
* Screenshots / Descriptions
* Ready for release
* Ship it