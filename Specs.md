## Abstract

Meow letters is a simple educational game for children to help them learn the alphabet. The default alphabet is English, but it should scale to any other alphabet. The goal of the game is to connect letters from a grid to form strings of consecutive letters and to keep as long as possible.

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
* `Complete Chain` - a chain that can have no additional letter from the grid appended. Suppose the grid contains "A", "B", "C". Complete chains can be "ABC" and "BC". "AB" is not a complete chain.

### Actions

* `Tap on a letter` - selects this letter, should have clear visual representation. If the letter is the first to be selected, then it marks the start of the chain.
* `Tap next correct letter` - selects this letter, is being added to the chain.
* `Tap next incorrect letter` - deselects the whole chain and adds time penalty.
* `Tap anywhere besides letters` - does nothing, keeps the state and the chain.
* `Tap Back button` - pauses the game and enters the Menu Screen.

If the first selected letter can form chains, then it stays selected and waits for next user tap. If second or later selected letter marks the end of the chain, the whole chain disappears and user scores some points. If the second or later selected letter is erroneous, then all the letters stay on the grid, user receives penalty, scores 0 points and new letters are added to the board. If the first selected letter can't form any chains with the existing letters, it doesn't disappear, it stays selected and waits for the next input (this allows user to have reverse it's mistake, even if he accidentally chosen the wrong start). 

### Time bar

Time bar has fixed duration - 7 seconds (adjustable). During that duration user should form one chain or no chain. When the counter expires, new letters are added to the grid, the old ones stay in the same positions. The number of letters is added according to the level.

If by the end of the counter, user forms no chain, then new letters appear and user scores 0 points. 

If by the end of the counter, user forms a chain, then the chain disappears, new letters appear and user scores points.

If user forms a complete chain before timer expires, then the chain disappears, counter restarts, new letters appear and user scores points for each letter. 

### Start of game

When the game starts, the user sees the grid filled with 3 "random" letters in random positions. The "random" letters actually contain a chain of 2 letters. At first the time bar is full, but starts to decrement immediately.

### Deselecting

Suppose user selected a a chain of `n` letters. A tap on any of the letters from the chain will deselect the tail including the tapped letter. A tap on the first letter, will deselect the whole chain. For example:

```
Selected: 'ABCD'
Tap 'D' -> remaining selected 'ABC'
Tap 'B' -> remaining selected 'A'
Tap 'A' -> remaining selected ''
```

### Letter choice

Letters can repeat themselves on the grid. The position of letters is chosen randomly from the free cells available. The choice of letters is partially random, partially precomputed. The precomputation is dependent on the level. The general formula is: precomputed_letters = level + 1. This is the minimum mandatory chain to provide. Additionally on a random chance the number of possible chains should be bigger. 

### Penalties

The penalty can be obtained if user forms an invalid chains, i.e. taps on two non-consecutive letters (S -> A, B -> A). In this case the timer is decremented by 1 second and all the letters are deselected.

### Levels and scores

Starting score - 0. Starting level - 1. User will be advanced to the next level, when the score is `100 * level`. For connecting `n` number of letters, `score += 5*(n-1)`.

### Winning and losing

Winners are users with the highest score. Higher the score, the better. 

It is the end of the game when the board is totally full and the user didn't manage create a chain util the timer expires. In case there are less available cells than the number of letter to appear on the board, the user loses.

### Gaming functions and metrics

Rate at which the number of new letters appear at level.

Chain length and number of predefined chains for each level.

[To be described]

## Menu screen

This is the entry point to all other screens. Therefore it contains buttons to:

* start the game
* continue the game (if a previous game exists)
* see personal highscores
* change settings

## Settings screen

Contains the following:

* your nickname
* sounds on/of
* choice of alphabet

## Highscores screen

Contains top 10 personal scores and a button to clear all history.