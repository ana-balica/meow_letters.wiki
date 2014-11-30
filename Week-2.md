## Tasks accomplished

1. Created the unstyled UI of Game Activity
   * Placed the simple widgets, like ProgressBar and TextViews in a RelativeLayout
   * Created a square game grid 5x5 with 25 square buttons. For that created custom views `SquareTableLayout`, `CustomTableRow` and `SquareButton`.
1. Informed myself on unit testing in Android, creating and running tests in Intellij IDEA using JUnit framework.
1. Create `Alphabet` class to store alphabet constants and point to the currently enabled alphabet. Create unittests for `Alphabet` class.
1. Created the skeleton of `Letter`, `LetterChain` and `LetterGrid` classes. 
1. Code `Letter` class `next()` and `previous()` methods + unittests. 
1. Code `LetterChain` class `isValid()` method + unittest.
1. Code adding and removing letters from `LetterChain` + unittests.
1. Read the docs about [ProgressBar](http://developer.android.com/reference/android/widget/ProgressBar.html) and [CountDownTimer](http://developer.android.com/reference/android/os/CountDownTimer.html).
1. Create a custom countdown timer of 3s that loops over infinitely and updates its current status via the top progress bar.


_Currently the classes are tightly coupled and aren't using any abstractions. The highly modular architecture might not be even necessary. Nevertheless possible future refactoring is kept in mind._