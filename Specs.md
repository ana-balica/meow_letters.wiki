## Abstract

Meow letters is a simple educational game for children to help them learn the alphabet. The default alphabet is English, but it should scale to any other alphabet. The goal of the game is to connect letters from a grid to form strings of consecutive letters.

## Screens

There should be 4 screens:

* menu screen
* game screen
* settings screen
* highscores screen (maybe integration with Google play games)

## Game screen

Game screen is the most important and should obtain the priority focus during development. It consists of a grid 5x5 cells, a time counter/bar, that shows how much time is left, current game level and number of points scored since the start of the game.

### Vocabulary

* `Grid` - 5x5 cells, hence 25 cells in total.
* `Letter` - any letter from the alphabet: "A", "V", etc.
* `Chain` - a consecutive chain of letters (according to the rules of the alphabet): "AB", "HIJ", "LMNOPQ", etc.

### Actions

* `Tap on a letter` - selects this letter, should have clear visual representation. If the letter is the first to be selected, then it marks the start of the chain.
* `Tap next correct letter` - selects this letter, is being added to the chain.
* `Tap next incorrect letter` - deselects the whole chain and adds time penalty.
* `Tap anywhere besides letters` - does nothing, keeps the state and the chain.
* `Tap Back button` - pauses the game and enters the Menu Screen.

If the first selected letter can form no chains, then it disappears and adds time penalty. If the first selected letter can form chains, then it stays selected and waits for next user tap. If second or later selected letter marks the end of the chain, the whole chain disappears and user scores some points. 

### Time bar

Time bar has fixed duration - 7 seconds (adjustable). During that duration user should form one chain or no chain. When the counter expires, new letters are added to the grid, the old ones stay in the same positions. The number of letters is added according to the level.

If by the end of the counter, user forms no chain, then new letters appear and user scores 0 points. 

If by the end of the counter, user forms a chain, then the chain disappears, new letters appear and user scores 5 points for each letter. 

### Start of game

When the game starts, the user sees the grid filled with 3 "random" letters in random positions. The "random" letters actually contain a chain of 2 letters. At first the time bar is full, but starts to decrement each second.