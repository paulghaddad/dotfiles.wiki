# Analyzing Shakespeare

Difficulty: Easy, but requires isolating an external service during testing.

As a Shakespeare buff, statistics junkie, and Unix lover, Ben finds himself wanting a command-line tool for analyzing Macbeth.

Write a command-line program that prints the number of lines spoken by each character in the play.

## Exercise instructions

Sample usage/output (using made-up numbers):

```
$ ruby macbeth_analyzer.rb
  543 Macbeth
  345 Banquo
  220 Duncan
  (etc.)
```

You can find an XML-encoded version of Macbeth here: http://www.ibiblio.org/xml/examples/shakespeare/macbeth.xml. Your program should download and parse this file at runtime.

Your solution must be tested, preferably via TDD. Running your tests should not download the play from the ibiblio.org server.

Note: some lines are attributed to a speaker called "ALL". Your program should ignore these.

# Sudoku Validator

Difficulty: Easy

Sudoku is a logic-based combinatorial number-placement puzzle. The objective is to fill a 9×9 grid with digits so that each column, each row, and each of the nine 3×3 sub-grids that compose the grid contains all of the digits from 1 to 9.

Write a command-line program that can read a file containing a Sudoku grid and validates it. The grid can be partially or completely solved. Return either a success message or a list of errors and their positions.

## Exercise instructions

Sample usage:

```
$ ./sudoku-validator valid_complete.sudoku
  This sudoku is valid.

$ ./sudoku-validator valid_incomplete.sudoku
  This sudoku is valid, but incomplete.

$ ./sudoku-validator invalid_complete.sudoku
  This sudoku is invalid.

$ ./sudoku-validator invalid_incomplete.sudoku
  This sudoku is invalid.
```

A Sudoku is valid if:
* It has no duplicates in a row
* It has no duplicates in a column
* It has no duplicates in a sub-group (the nine smaller 3x3 grids).

INPUT FILES

The input files look like this

```
8 5 0 |0 0 2 |4 0 0 
7 2 0 |0 0 0 |0 0 9 
0 0 4 |0 0 0 |0 0 0 
------+------+------
0 0 0 |1 0 7 |0 0 2 
3 0 5 |0 0 0 |9 0 0 
0 4 0 |0 0 0 |0 0 0 
------+------+------
0 0 0 |0 8 0 |0 7 0 
0 1 7 |0 0 0 |0 0 0 
0 0 0 |0 3 6 |0 4 0 
```

Important: zeros represent squares which do not have a value assigned yet. Having multiple zeroes in a row, column, or subgroup does not make the puzzle invalid.

HOW TO KNOW YOU'RE DONE

This exercise provides a set of high-level integration tests that will pass when you're done. You will very likely want to write additional unit tests to test-drive your classes.

# Ranking Poker Hands

Difficulty: Easy

Write a program that accepts two poker hands and returns the winner.

## Exercise instructions

Write a program to evaluate poker hands and determine a winner.

This guide to poker hand strengths maybe useful.

Your program should accept hands in the following representation:

```
# This is a hand with 

# an Ace of spades,
# a King of diamonds,
# a Ten of hearts,
# a Jack of clubs,
# and a Queen of hearts.
["AS", "KD", "TH", "JC", "QH"]

# Another hand:
["2C", "5D", "9S", "3H", "TS"]
```

Assume all hands have five cards.

Your program should accept two hands and return the winning hand.

Example usage:

```
hand_1 = %w(2S 2D AH 3S 5S)
hand_2 = %w(2H 2C KH 5H 9C)

HandEvaluator.new.return_stronger_hand(hand1, hand2)
  # => ["2S", "2D", "AH", "3S", "5S"]
```

Note that you must handle ties. In the example above, both hands have a pair, but hand_1 has a higher "kicker" (the Ace).

Make sure your test suite encodes these rules as clearly as possible. Imagine someone wasn't familiar with the rules of hand rankings—would your tests be a good guide?

# Solving Every Sudoku

Difficulty: Hard.

Your challenge is to write a program that can solve every Sudoku puzzle.

This challenge has some depth to it. It is possible to create a naive solution that can solve easy puzzles but fail to complete harder puzzles.

To help you, a valuable external resource is provided in the exercise instructions.

## Exercise instructions

Use the SudokuSolver class (located in lib/sudoku_solver.rb) to solve a given Sudoku puzzle and output the results to the screen.

Make sure all tests are passing by running:

```
rake
```

FIXTURE DATA

Two puzzles are provided for you for testing purposes. One is easy. The other is hard.

The puzzles are represented like this:

```
3 0 6 |0 1 5 |0 0 0
0 0 4 |0 0 0 |3 0 0
0 0 0 |0 6 8 |1 9 4
------+------+------
0 8 0 |0 0 6 |0 0 0
0 0 0 |2 4 9 |6 0 1
6 4 0 |0 0 0 |2 0 5
------+------+------
0 0 8 |0 0 3 |0 1 0
0 3 7 |8 9 1 |4 6 2
0 2 0 |6 0 0 |8 0 0
```

Important: zeros represent squares which do not have a value assigned yet. Having multiple zeroes in a row, column, or subgroup does not make the puzzle invalid.

RESOURCES

Solving Every Sudoku Puzzle is an excellent article by Peter Norvig. He provides an in-depth discussion of his approach and a complete solution in Python. Don't underestimate the value of reading through this article carefully.

# The Wiley Word Square

Difficulty: Hard.

Write a program to find the largest possible square of letters such that every row forms a word (reading left to right) and every column forms a word (reading top to bottom).

Sound easy? See if you can find a 7x7 in under 30 seconds.

## Exercise instructions

Write a program to find the largest possible square of letters such that every row forms a word (reading left to right) and every column forms a word (reading top to bottom).

Here's an example:

```
cat
are
bee
```

Sound easy? See if you can find a 6x6 in under a minute.

WHAT YOU'LL LEARN

This challenge will expose you to a useful and interesting data structure, as well as force you to think about how to solve a somewhat-complicated problem. Completing this exercise will improve your ability to design algorithms to solve problems.

RESOURCES

A words.lst file is provided. Use this as your dictionary.
You might find a trie to be a useful data structure for this challenge. The algorithms gem has a nice implementation of one.
You might also find this Wikipedia entry helpful.

SUBMITTING

Include a file called best_result with the largest square you found and how long it took.