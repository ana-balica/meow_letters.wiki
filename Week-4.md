## Tasks accomplished

1. Check if a `LetterChain` is final within a `LetterGrid`.
1. Dummy representations of `Score` and `Level`.
1. Fix the bug with selecting/unselecting letter buttons.
1. Refactor `Letter` class - keep track of its position (row, column) if provided.
1. On timer finish deselect elements and if valid remove the letters from the grid and hide in the UI.
1. On every button tap check if chain is valid and final.
1. Implement `Score` class
1. Implement `Level` class
1. Refactor `GameActivity` - keep all the ids of the buttons in a same-size matrix as the grid. Access the buttons from this matrix instead of finding the id from the id string.
1. Update the score and the level in the UI.
1. Fix the bug within `LetterGrid.contains()`.
1. Code the timer penalty in case of mistake.