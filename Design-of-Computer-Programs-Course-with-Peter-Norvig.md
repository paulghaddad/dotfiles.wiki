# Design of Computer Programs Course with Peter Norvig

* [Lesson 1](https://github.com/paulghaddad/dotfiles/wiki/Design-of-Computer-Programs-Course-with-Peter-Norvig#lesson-1)
* [Lesson 2](https://github.com/paulghaddad/dotfiles/wiki/Design-of-Computer-Programs-Course-with-Peter-Norvig#lesson-2)
  * [Zebra Puzzle](https://github.com/paulghaddad/dotfiles/wiki/Design-of-Computer-Programs-Course-with-Peter-Norvig#zebra-puzzle)
  * [Cryptoarithmetic](https://github.com/paulghaddad/dotfiles/wiki/Design-of-Computer-Programs-Course-with-Peter-Norvig#cryptoarithmetic)
* [Lesson 3](#lesson-3)
  * [Regular Expressions Review](#regular-expressions-review)
  * [Building a basic regular expression matcher engine](#building-a-basic-regular-expression-matcher-engine)
  * [Language](#language)
  * [Regular Expressions](#language)
  * [Compiling](#compiling)
  * [Building our Compiler](#building-our-compiler)
  * [Recognizer and Generator Tasks](#recognizer-and-generator-tasks)
  * [Languages](#languages)
  * [Summary](#lesson-3-summary)

***

# Lesson 1

## Objectives of the course:
* The design process: how to take what you already know and put them together to solve a problem.
* The attributes of good programs: correctness; efficiency; generality.
* A process for thinking about design: going from the uncertain stage of not knowing what the problem is about to working your way through to a good solution.
* A set of tools for you to use along the way.

## Outlining the problem

We go through the following steps:
1. **Understand:** Starting with a vague understanding of the problem, we refine our understanding of the problem. 
2. **Specify:** We specify that into a formal specification of the problem, which is amenable to being coded.
3. **Design:** We design the solution to the problem, ending up with working code.

In the understanding phase, make a list of the concepts we have to deal with.

For this Poker program, these are the concepts (Understand phase) that are then specified (Specify phase):

```
# Data to deal with
* Hands
* Cards
* Ranks
* Suits

# Operations/functions on the data
* poker(hands) -> hands
* hand rank, ie hand -> 2 pair, n-kind, straight, flush
```

## Poker Problem: creating the high-level interface of the `poker` function

```
def poker(hands):
    "Return the best hand: poker([hand,...]) => hand"
    return max(hands, key=hand_rank)

def hand_rank(hand):
    # will be implemented later on, for now assume it provides a rank given a hand
    pass
```

## Testing

Tests are a vital part of software development. Each part of the specification gets turned into a piece of code that implements it and a test that tests it. If you don't have tests you won't have confidence and won't know if later changes break your code. Remember that to be a good programmer you must be a good tester.

## Testing for Extreme Values

It is important to test the boundaries or extreme values of your program. In this Poker program, testing one hand against itself is an example:

```
assert poker([fh, fh]) == fh
```

Other examples are the number of hands passed to the `poker` function. What if 0, 1 or 100 items are passed in? One hand is a good extreme values, because even though Poker is not normally played with one hand, nothing in the specification rules it out. Zero hands is problematic. Nothing is mentioned in the specification, but the `poker` function should return one hand. So in this case, raising an error makes sense (returning `None` is also reasonable). On the other end of the spectrum, testing `poker` with 100 hands ensures it works correctly with a lot of hands.

```
# Test extreme values

# 1 hand
assert poker([fh]) == fh

# 100 hands
assert poker([sf] + 99*[fh]) == sf
```

## First pass at implementing `hand_rank` function

One way to implement `hand_rank` is for it to return a number indicating the rank. Then the `max` function would be able to use this as the key to compare ranks. We can write the code we wish we had:

```
def poker(hands):
  return max(hands, key=hand_rank)

def hand_rank(hand):
  "Return a value indicating the ranking of a hand."
  # Extract ranks from the hand  
  ranks = card_ranks(hand)
  # Check if it's a straight flush
  if straight(ranks) and flush(ranks):
    return 8 # there are 9 possible levels of poker hands, so return 0-8
  elif kind(4, ranks):
    return 7
  ...
```

This implementation would work for most hands, but not all. A pair of 10s would return the same value as a pair of 9s, even though the former ranks higher.

## How to represent the rank

So returning a single integer to represent the rank of a hand won't work because we need to distinguish between hands of the same type. We have some choices on how to go about this. Here's three options:

```
# Representing 99995 and 33332 (both four of a kinds)
Using an int: 70905 / 70302
Using a real number: 7.0905  7.0302
Using a tuple: (7, 9, 5) / (7, 3, 2)
```

Although any of the three would work, a tuple is best. The different components of the rank are already split out. Also, tuples can be compared and work in the same lexicographic fashion as strings, being compared left to right:

```
(7, 9, 5) > (7, 8, 4) => True
'hello' > 'help' => True
```

This is exactly what we want as 99995 ranks higher that 33332.

Here's how we can represent a variety of hands using tuples:

```
# Straight Flush, Jack high (J, 10, 9, 8, 7)
(8, 11) => 11 represents the Jack high

# Four Aces and a Queen Kicker
(7, 14, 12)

# Full House, 8s over Kings
(6, 8, 13)

# Flush, 10-8 high (10, 8, 7, 5, 3)
(5, [10, 8, 7, 5, 3]) # we need all the cards in the hand to break all possible ties

# Straight, Jack high (J, 10, 9, 8, 7)
(4, 11)

# Three 7s (7, 7, 7, 5, 2)
(3, 7, [7, 7, 7, 5, 2]) # may need a tiebreaker if someone else has three 7s and a 5

# Two Pair, Jacks and 3s (J, J, 3, 3, K)
(2, 11, 3, [13, 11, 11, 3, 3])

# Pair of 2s, Jack high (2, 2, J, 6, 3)
(1, 2, [11, 6, 3, 2, 2])

# High-card (7, 5, 4, 3, 2)
(0, [7, 5, 4, 3, 2])
```

## Implementing the `hand_rank` function

```
def hand_rank(hand):
    ranks = card_ranks(hand)
    if straight(ranks) and flush(hand):
        # We only need the high card to break ties
        # A A A A 4 => (8, 14)
        return (8, max(ranks)) 
    elif kind(4, ranks):
        # kind must return the rank of the kind
        # 9 9 9 9 3 => (7, 9, 3)
        return (7, kind(4, ranks), kind(1, ranks))
    elif kind(3, ranks) and kind(2, ranks):
        return (6, kind(3, ranks), kind(2, ranks))
    elif flush(hand):
        return (5, ranks)
    elif straight(ranks):
        return (4, max(ranks))
    elif kind(3, ranks):
        return (3, kind(3, ranks), ranks)
    elif two_pair(ranks):
        pairs = two_pair(ranks)
        return (2, two_pair(ranks), ranks)
    elif kind(2, ranks):
        return (1, kind(2, ranks), ranks)
    else:
        return (0, ranks)
```

A couple notes here. We need to make sure our implementation matches the spec we wrote in the section above on representing various hands, considering ties. `#kind` is also noteworthy. We are overloading it's return value in a sense. In the `elif`, we are relying on the fact that it returns a truthy value if there is indeed a kind. Then, we also have it return the card rank of the kind we're searching for. As long as we don't have it return 0 (which is falsy), this approach will work.

Also note that we're writing code as we want it to behave. `kind`, `two_pair`, `straight` and `flush` aren't implemented yet, but we're assuming how they respond to input.

## Implementing the `card_rank` function

Two different approaches to solving this problem:
  * Dictionary lookup
  * String lookup

Either works, but the string lookup is simpler.

```
# Dictionary Lookup

CARD_RANK_TO_VALUES = {
    '2': 2,
    '3': 3,
    '4': 4,
    '5': 5,
    '6': 6,
    '7': 7,
    '8': 8,
    '9': 9,
    'T': 10,
    'J': 11,
    'Q': 12,
    'K': 13,
    'A': 14
}

def card_ranks(cards):
    "Return a list of the ranks, sorted with higher first."
    ranks = [CARD_RANK_TO_VALUES[r] for r,s in cards]
    return sorted(ranks, reverse=True)

# String Lookup

def card_ranks(cards):
    "Return a list of the ranks, sorted with higher first."
    ranks = ['--23456789TJQKA'.index(r) for r,s in cards]
    return sorted(ranks, reverse=True)
```

## Implement `straight` and `flush` functions

Starting with tests first, here's the implementations I came up with for these functions:

```
# Straight

def straight(ranks):
    "Return True if the ordered ranks from a 5-card straight"
    return ranks == [max(ranks) - rank for rank in range(5)]

# Norvig had this solution, which is similar in terms of complexity to mine
# I like either one

def straight(ranks):
    "Return True if the ordered ranks from a 5-card straight"
    return (max(ranks) - min(ranks) == 4 and len(set(ranks)) == 5)
```

```
# Flush

def flush(hand):
    "Return True if all the cards have the same suit"
    suits = [s for r, s in hand]
    unique_suits = set(suits)
    return len(unique_suits) == 1
```

## Implement `kind`

This was my solution:

```
def kind(n, ranks):
    """
    Return the first rank that this hand has exactly n of.
    Return None if there is no n-of-a-kind in the hand.
    """
    n_counts = {}
    for rank in ranks:
        if rank in n_counts:
            n_counts[rank] += 1
        else:
            n_counts[rank] = 1

    for rank, count in n_counts.items():
       if count == n:
           return rank
    
    return None
```

And this was Norvig's, taking advantage of the `count` method on lists:

```
def kind(n, ranks):
    """
    Return the first rank that this hand has exactly n of.
    Return None if there is no n-of-a-kind in the hand.
    """
    for rank in ranks:
        if ranks.count(rank) == n:
            return rank

    return None
```

This is much, much simpler.

## Implement `two_pair`

Here's my solution:

```
def two_pair(ranks):
    """
    If there are two pair, return the two ranks as a
    tuple: (highest, lowest); otherwise return None.
    """
    unique_ranks = set(ranks)
    pairs = []
    for rank in unique_ranks:
        if ranks.count(rank) == 2:
            pairs.append(rank)

    if len(pairs) == 2:
        return tuple(pairs)
    else:
        return None
```

And here's Norvig's:

```
def two_pair(ranks):
    """
    If there are two pair, return the two ranks as a
    tuple: (highest, lowest); otherwise return None.
    """
    high_pair = kind(2, ranks)
    # reversed returns a iterator object, which must be converted to a list
    low_pair = kind(2, list(reversed(ranks))) 

    if high_pair and low_pair and high_pair != low_pair:
        return (high_pair, low_pair)
    else:
        return None
```

I think that this is defined in terms of `kind`. I think this solution is slightly better because it doesn't do a type conversion on the list.

## Handling Ace Low straights

We need to handle the case when we have a Ace Low straight: A, 2, 3, 4, 5.

There seem to be three functions where we need to make changes:
* `straight`
* `card_ranks`
* `hand_ranks`

But we should be able to do better by isolating this change to one location. 

**Rule of thumb:** The amount of change to the code should be proportional to the amount of change in the conceptualization.

We have one change in conceptualization (an Ace can be part of a low straight); hence, we should strive to make one change to the code.

## Making the change to handle Ace Low straights

We can isolate this change to the `card_ranks` function:

```
ACE_LOW_STRAIGHT = [14, 5, 4, 3, 2]

def card_ranks(cards):
    "Return a list of the ranks, sorted with higher first."
    ranks = ['--23456789TJQKA'.index(r) for r,s in cards]
    sorted_ranks = sorted(ranks, reverse=True) # we could also use ranks.sort() to sort in place
    return [5, 4, 3, 2, 1] if (sorted_ranks == ACE_LOW_STRAIGHT) else sorted_ranks
```

## Handling ties

As our program stands, the `poker` function will pick only one hand as the winner, even though there could be ties. To handle this, we _should not_ change `hand_rank`, because it should return the same value for both. Better, we should change the consumer, `poker`, to instead return a list of the winners instead of just one of them. We could also create a new function, such as `poker_with_ties`, but this isn't as good as then what's the point of the `poker` function then. The game of poker should handle ties correctly, and thus, we should modify `poker`.

First, `poker` currently has the right idea: it goes through the list of hands and returns the max:

```
def poker(hands):
    "Return the best hand: poker([hand,...]) => hand"
    return max(hands, key=hand_rank)
```

What we want is to return a collection, so let's invent a new function, `allmax`, that does this:

```
def poker(hands):
    "Return the best hand: poker([hand,...]) => hand"
    return allmax(hands, key=hand_rank)

def allmax(iterable, key=None):
    "Return a list of all items equal to the max of the iterable."
    max_hand = max(iterable, key=key)
    max_hands = []
    for hand in iterable:
        if key(hand) == key(max_hand):
            max_hands.append(hand)

    return max_hands
```

My solution is above. My approach is to find the max value for the key and then filter the iterable by this key. However, I am not accounting for the key being `None`. I need to establish a default by creating a lambda. Also, I can take the approach of going through the iterable, setting a variable to the max hand if it's not set or if it's greater than the current max. Then if it's equal, just appending to it. This is my next iteration, forgetting about using `max` and creating variables that store the current max value for later comparisons.

This allows for an optional `key` parameter as well as avoiding `max`:

```
def allmax(iterable, key=None):
    "Return a list of all items equal to the max of the iterable."
    max_hands, current_max_hand = [], iterable[0]
    key = key or (lambda x: x)

    for hand in iterable:
        if key(hand) > key(current_max_hand):
            current_max_hand = hand
            max_hands.clear()
            max_hands.append(hand)
        elif key(hand) == key(current_max_hand):
            max_hands.append(hand)

    return max_hands
```

Finally, here's my final result, taking more inspiration for Norvig's solution:

```
def allmax(iterable, key=None):
    "Return a list of all items equal to the max of the iterable."
    max_hands, max_hand_value = [], None
    key = key or (lambda x: x)

    for hand in iterable:
        hand_value = key(hand)
        if not max_hands or hand_value > max_hand_value:
            max_hands, max_hand_value = [hand], key(hand)
        elif hand_value == max_hand_value:
            max_hands.append(hand)

    return max_hands
```

## Dealing hands

Now, let's write a function that will deal a number of hands. Here's my initial solution:

```
def deal(numhands, n=5, deck=DEFAULT_DECK):
    """Return a list of numhands of hands consisting of n cards"""
    dealt_hands = []
    random.shuffle(deck)

    for i in range(numhands):
        new_hand = []
        for j in range(n):
            new_hand.append(deck.pop(0))

        dealt_hands.append(new_hand)

    return dealt_hands
```

And here's my second implementation using list comprehensions. Much tidier and instead of using a `for` loop to go through the deck, I slice sets of `n` cards of the deck.

This is better, not only because it's more concise, but because I'm not mutating the deck by popping cards off it.

```
def deal(numhands, n=5, deck=DEFAULT_DECK):
    """Return a list of numhands of hands consisting of n cards"""
    dealt_hands = []
    random.shuffle(deck)

    return [deck[i*n:i*n+n] for i in range(numhands)]
```

## Dimensions of Programming

In the real world, problems tend to solve not one specific puzzle, but rather occupy a point in an environment that evolves over time. We can plot this evolution on a multi-dimensional space that has a number of dimensions/axes:

* Correctness: does the program do the right thing?
* Efficiency: does it do it fast enough?
* Features: what does it do?
* Elegance: this is not optional; it encompasses a number of attributes (usually ending in "ity"), such as clarity, simplicity and generality.

![Dimensions of Programming](https://github.com/paulghaddad/dotfiles/blob/master/images/design_of_computer_programs_course/dimensions_of_programming.png)

So our program occupies a point in this space. We really want it to be on the right side, where the correctness is high. Over time, the program evolves and moves along some of the other dimensions. For example, if the program is too slow, we have to move it up the efficiency dimensions. Over time, we'll add more features to our program (for example, when we added features for handling ties), so it will also move along that dimension. We'll also like to increase it's elegance without changing the other dimensions. While it doesn't help too much right how, it gives you optionality for the future. It is easier to maintain, adjust, etc. You're buying time in the future by increasing its elegance today.

When considering where to move your program, keep the following maxim from Voltaire in mind:

_The best is the enemy of the good_

If you strive for perfection, you may make a bad engineering tradeoff. Getting to 100% correctness will divert your attention from something else, such as adding more features. Learn to be a good engineer and make good tradeoffs. Always consider the benefits as well as the cost to move along the dimensions. Understand which dimensions are most important for your program at a given point in time and understand the tradeoffs involved.

## Refactoring

Refactoring moves us along the elegance dimension without changing the other dimensions. The goal is to make the program clearer and easier to maintain.

For example, this line is violating the Don't Repeat Yourself (DRY) principle:

```
    elif kind(3, ranks) and kind(2, ranks):
        return (6, kind(3, ranks), kind(2, ranks))
```

Ask yourself: is there a way to refactor this so I'm not repeating myself?


A new way to represent the hands

Consider the hand `7, 10, 7, 9, 7`

Instead of ordering the cards and asking is it a full house, is it a flush, etc, the only thing that's really necessary are:

1. The counts of the different types of card ranks:
2. The cards that correspond to the ranks

```
# group first returns the three different ranks (3 of a kind and two single cards)
# group also returns the cards corresponding to the ranks: 3 sevens, 1 ten, 1 nine; sorted biggest first

group(7, 10, 7, 9, 7) => (3, 1, 1), (7, 10, 9)
```

And here's the refactoring:

```
score   counts
9       (5,)             # 5 of a kind
8                        # Straight Flush
7       (4, 1)           # 4 of a kind
6       (3, 2)           # Full House
5                        # Flush
4                        # Straight
3       (3, 1, 1)        # 3 of a kind
2       (2, 2, 1)        # 2 pair
1       (2, 1, 1, 1)     # 1 pair
0       (1, 1, 1, 1, 1)  # High card
```

Doing it in this fashion allowed us to realize the following abstraction. The different cards ranks (except for combinations that depend on suit, such as flushes, and order, such as straights) are ordered by the possible partitions of 5. Poker indeed has a name for each possible partition and they are in lexicographic order.

```
(5,)
(4, 1)
(3, 2)
(3, 1, 1)
(2, 2, 1)
(2, 1, 1, 1)
(1, 1, 1, 1, 1)
```

So this will change the return signature of `hand_rank`, but still return the higher score for the higher hand. We are also returning the ranks in all cases (in the previous version of `hand_rank` we only returned the ranks if they were needed for a tie-breaker).

Here's the final refactored function, which allows us to get rid of `flush`, `straight`, `kind` and `two_pair` because we're operating at a higher level of abstraction (the partitions) and asking separate questions to determine if it's a kind or two pair, etc.

```
def hand_rank(hand):
    "Return a value indicating the ranking of a hand."
    # counts is the count of each rank; rank lists corresponding ranks
    # E.g, '7 T 7 9 7' => counts = (3, 1, 1); ranks = (7, 10, 9)
    groups = group(['--23456789TJQKA'.index(r) for r,s in hand])
    counts, ranks = unzip(groups)
    if ranks == (14, 5, 4, 3, 2):
        ranks = (5, 4, 3, 2, 1)
    straight = len(ranks) == 5 and max(ranks)-min(ranks) == 4
    flush = len(set([s for r,s in hand])) == 1
    return (9 if (5,) == counts else
            8 if straight and flush else
            7 if (4, 1) == counts else
            6 if (3, 2) == counts else
            5 if flush else
            4 if straight else
            3 if (3, 1, 1) == counts else
            2 if (2, 2, 1) == counts else
            1 if (2, 1, 1, 1) == counts else
            0), ranks


def card_ranks(cards):
    "Return a list of the ranks, sorted with higher first."
    ranks = ["--23456789TJQKA".index(r) for r, s in cards]
    sorted_ranks = sorted(ranks, reverse=True)
    return [5, 4, 3, 2, 1] if (sorted_ranks == ACE_LOW_STRAIGHT) else sorted_ranks


def group(items):
    """
    Return a list of [(count, x)...], highest count first, then highest x first.
    """
    groups = [(items.count(x), x) for x in set(items)]
    return sorted(groups, reverse=True)


def unzip(pairs):
    return zip(*pairs)
```

## One more refactoring

One thing to note is that we can refactor the case statement to a lookup table to simplify the function. In addition, we use different scoring values for the top two hands to allow us to dynamically score straight flushes (4 + 5 = 9); straights (4 + 0 = 4) and flushes (0 + 5 = 5). This greatly reduces the length of the function.

```
COUNT_RANKINGS = {
    (5,): 10,
    (4,1): 7,
    (3,2): 6,
    (3,1,1): 3,
    (2,2,1): 2,
    (2,1,1,1): 1,
    (1,1,1,1,1): 0
}

def hand_rank(hand):
    "Return a value indicating the ranking of a hand."
    # counts is the count of each rank; rank lists corresponding ranks
    # E.g, '7 T 7 9 7' => counts = (3, 1, 1); ranks = (7, 10, 9)
    groups = group(['--23456789TJQKA'.index(r) for r,s in hand])
    counts, ranks = unzip(groups)
    if ranks == (14, 5, 4, 3, 2):
        ranks = (5, 4, 3, 2, 1)
    straight = len(ranks) == 5 and max(ranks)-min(ranks) == 4
    flush = len(set([s for r,s in hand])) == 1

    return max(COUNT_RANKINGS[counts], 4*straight + 5*flush), ranks
```

## Lessons Learned

1. Start by understanding the problem. Look at the specification and see if it makes sense. If it doesn't, talk to people and try to figure it out. Consider different ways of trying to make sense of it.
2. Define the pieces of the problem: we had cards, ranks, suits, etc. Figure out everything there is to represent the problem.
3. Reuse the pieces that you have. We used functions from `random`, etc instead of building it ourselves.
4. Test. You don't know what your program does unless you can specify it both in terms of the pieces (#2) and the tests that tell you what it is that this program does.
5. Explore the design space: understand the dimensions of programming (correctness; efficiency; elegance; features), decide where in the design space you want to be, keep moving in the right direction and use good taste to know when to stop.

# Shuffle Bonus Lesson

## Function types

Functions can be broken down into two types:

* Computing: Also known as pure functions. They take in input and compute a result, without modifying the input. Examples are `sorted` and `sin`.
* Doing: They take in an input and modify it (and the state of the world). In other words, they perform side effects. Examples are `sort` and `shuffle`.

Benefits of pure functions are:

* Easier to test (one line vs. three in the case below):

```
# Testing a pure function
assert sorted([2, 3, 1]) == [1, 2, 3]

# Testing a doing function
input = [3, 2, 1] # set up state
input.sort() # call the function
input == [1, 2, 3] # inspect the state

```

In general, the more functions that _do_ rather than _compute_, the more work we'll have to set up our tests and assert against the results.

## Office Hours

### Top-down vs. bottom-up design

In this poker program, we built it from the top-down, implementing functions along the way that we wish we had, such as "the winner of the poker program is the hand with the highest rank." Don't be afraid of wishing thinking, pretending a function exists before it's implemented.

The top-down approach is often better when we have an idea of the domain, such as poker in this case. We can program top-down, or outside-in. Other times, we are vague on the domain, and it's better to build bottom-up. We'll build the small pieces that comprise the program and explore how they relate to each other as we build up, learning along the way. With everything in programming: it depends.

## Problem Set 1

### Seven Card Stud

Write a function best_hand(hand) that takes a seven card hand as input and returns the best possible 5 card hand. The itertools library has some functions that may help you solve this problem.

My initial solution:

```
import itertools
from poker import allmax, hand_rank


def best_hand(hand, n=5):
    """From a 7-card hand, return the best 5 card hand."""
    five_card_combinations = itertools.combinations(hand, n)

    best_hands = [list(hand) for hand in allmax(five_card_combinations, key=hand_rank)]
    return best_hands[0]
```

Refactored solution:

Key points:
* The specification only asked me to return the _single_ best hand, not _all_ of them. Thus, `hand_rank`, not `allmax`, is the more appropriate function to use.
* `combinations` is a better name than `five_card_combinations` because `n` allows the hand size to vary.

```
import itertools
from poker import hand_rank


def best_hand(hand, n=5):
    """From a 7-card hand, return the best 5 card hand."""
    combinations = itertools.combinations(hand, n)

    return max(combinations, key=hand_rank)
```

# Lesson 2

## Back of the Envelope Calculations

Using the "Back of the Envelope" is a valuable skill for a programmer. It will give you the virtue of laziness, which is good. It allows us to say we're going to come up with the simplest design we can, validate that this design is efficient enough for what we're trying to do and then we can stop, not having to make it more complex.

One of the goals of this course is to manage complexity, and one of the best ways to do so is to get rid of complexity altogether, instead going for the simple solution. This will keep our designs simple.

## Zebra Puzzle

[Overview of the problem](https://en.wikipedia.org/wiki/Zebra_Puzzle)

### Zebra Problem: Concept Inventory

We will first start off with a concept inventory, where we'll go through the problem statement and identify important concepts and groupings.

![Concept Inventory](https://github.com/paulghaddad/dotfiles/blob/master/images/design_of_computer_programs_course/zebra-puzzle-concept-inventory.png)

The other thing to consider is whether the different property groups are important. The answer is yes: we need to keep track of these properties and which group they belong to because only one house can be the red one, for example. The specific property groups matter.

### Zebra Problem: Making the Assignments

There are two ways we can assign properties to each of the five houses:

* Deduce which properties are assigned to which houses
* Try different possibilities and see if an assignment works (ie put the Englishman in House 1, then House 2, etc, and see what works)

Doing this deductively will require us to be very clever and it's more challenging. Let's just try things and see if we can get by with the easier approach; furthermore, let's see if we can get the computer to do the work for us.

We will start with trying the Englishman in House 1:

`Englishman <=> House 1`

What this means is that the Spaniard can _only_ be in Houses 2-5.

Now, how many different permutations are there for this first assignment? (Englishman <=> House 1)

_Answer:_ `5! = 5 * 4 * 3 * 2 * 1 = 120` possibilities. If we assign the Englishman to House 1, then that leaves four possibilities for the second house, then if we fix another nationality in the second house, that leaves three possibilities for the third house, etc.

Now, let's extend this further and determine the number of possibilities if we consider all give property groups (nationality; color; pet; drink; smoke):

_Answer:_ `5! ** 5` because each property has `5!` possibilities and we need to multiply the number of possibilities for each property times the number of possibilities for each other property. This is approximately 24.9 billion possibilities!

### Analyzing this Brute Force Approach

So is it possible for us to reach a solution in a timely fashion with our computing resources? Our computers can perform ~1 billion calculations per second, assuming we aren't wasting resources. So we're in this middle ground. If there were only 1 million possibilities, we could definitely do the brute force approach; if there were 5 trillion possibilities, we definitely could not. 

With ~20 billion, we aren't sure if the brute force approach is possible, we need to refine the result to determine is it's possible. Consider the space of solutions in terms of execution time as a contour map. We are happy in the millions space and unhappy in the trillions. In the trillions, we'd need to find a path back into the other spaces. We're unsure in the billions space; we may be okay, but we also might need to find a path back into the millions space.

When analyzing approaches, we need to think in terms of these contour maps. We need to know where we are and if we need to travel down into a lower space. But we also need to know when to stop, where the approach is in a space where we can arrive at a solution in a timely fashion. We don't want to waste time trying to go any lower than we need to.

![Contour Map of Possibilities](https://github.com/paulghaddad/dotfiles/blob/master/images/design_of_computer_programs_course/contour-map.png)

### How to design our assignments

There are three possibilities that come to mind for designing how properties are assigned to houses:

```
# Approach 1

# The five houses are stored in an array:
houses = [house1, house2, ...]

# We assign a property to each house, which in turn is a set
houses[1].add('red')  # house_1 = set('red',...)

# Approach 2

# Instead of a set, each house is a class with attributes mapped to each of the five properties
houses[1].color = 'red'

# Approach 3

# We simply assign red to the value 1

red = 1
```

Although all three approaches can work, the third approach is the simplest, so we'll try to run with this to start.

The third approach will require us to manage the groupings, whereas the first two approaches do it for us. Here's one way we can manage the groupings for the third approach:

```
('red', 'green', 'ivory', 'yellow', 'blue') = [1, 2, 3, 4, 5]
```

So `[1, 2, 3, 4, 5]` above is only one of the possible combinations. We can create a skeleton program that will assign the color properties to all possibilities of house orderings:

```
houses = [1, 2, 3, 4, 5]

# all possible permutations of house orderings
orderings = itertools.permutations(houses, 5)

for ('red', 'green', 'ivory', 'yellow', 'blue') in orderings:
  ///
```

### Creating the program for the brute force approach

Here's our initial shell of a program:

```
import itertools

houses = [1, 2, 3, 4, 5]
orderings = itertools.permutations(houses)

for (red, green, ivory, yellow, blue) in orderings:
    for (Englishman, Spaniard, Ukranian, Japanese, Norweigian) in orderings:
        for (dog, snails, fox, horse, ZEBRA) in orderings:
            for (coffee, tea, milk, oj, WATER) in orderings:
                for (OldGold, Kools, Chesterfields, LuckyStrike, Parliaments) in orderings:
                    # Constraints here
```

Based on our previous back of the envelope calculation of `5! ** 5` possible permutations, the runtime will take around 1-3 hours to complete. In order to shorten this up, we need to fill in the constraints defined by the problem specification:

```
1 There are five houses.

2 The Englishman lives in the red house.

3 The Spaniard owns the dog.

4 Coffee is drunk in the green house.

5 The Ukrainian drinks tea.

6 The green house is immediately to the right of the ivory house.

7 The Old Gold smoker owns snails.

8 Kools are smoked in the yellow house.

9 Milk is drunk in the middle house.

10 The Norwegian lives in the first house.

11 The man who smokes Chesterfields lives in the house next to the man with the fox.

12 Kools are smoked in a house next to the house where the horse is kept.

13 The Lucky Strike smoker drinks orange juice.

14 The Japanese smokes Parliaments.

15 The Norwegian lives next to the blue house.

Who drinks water? Who owns the zebra?

Each house is painted a different color, and their inhabitants are of different nationalities, own different pets, drink different beverages and smoke different brands of American cigarettes.
```

Note that the first constraint, is complete: we have defined 5 total houses.

### Constraint #2: Englishman lives in the red house

We can use a simple `if` condition to check if `red` is assigned the same house number as `Englishman`. This will satisfy constraint #2.

```
import itertools

houses = [1, 2, 3, 4, 5]
orderings = itertools.permutations(houses)

for (red, green, ivory, yellow, blue) in orderings:
    for (Englishman, Spaniard, Ukranian, Japanese, Norweigian) in orderings:
        for (dog, snails, fox, horse, ZEBRA) in orderings:
            for (coffee, tea, milk, oj, WATER) in orderings:
                for (OldGold, Kools, Chesterfields, LuckyStrike, Parliaments) in orderings:
                    # Constraint #2: The Englishman lives in the red house
                    if (red == Englishman): 

```

### Add helper functions to determine house locations relative to each other

The problem specification has the concept of a house located to the immediate right of another house, as well as two houses located next to each other. Let's add two helper functions to determine if this is the case.

```
def imright(h1, h2):
    "House h1 is immediately right of h2 if h1-h2 = 1"
    return h1 - h2 == 1


def nextto(h1, h2):
    "Two houses are next to each other if they differ by 1"
    return abs(h1 - h2) == 1
```

### Add remaining constraints

We define the `first` and `middle` houses because they are defined in some of the constraints. Next, we convert our `orderings` sequence to a `list` in order to iterate through them. While this solution works after a few hours, it is also ugly. We can instead right it as a generator.

```
import itertools


def imright(h1, h2):
    "House h1 is immediately right of h2 if h1-h2 = 1"
    return h1 - h2 == 1


def nextto(h1, h2):
    "Two houses are next to each other if they differ by 1"
    return abs(h1 - h2) == 1


def zebra_puzzle():
    "Return a tuple (WATER, ZEBRA) indicating their house numbers."
    houses = first, _, middle, _, _ = [1, 2, 3, 4, 5]
    orderings = list(itertools.permutations(houses)) # Constraint 1

    for (red, green, ivory, yellow, blue) in orderings:
        for (Englishman, Spaniard, Ukranian, Japanese, Norweigian) in orderings:
            for (dog, snails, fox, horse, ZEBRA) in orderings:
                for (coffee, tea, milk, oj, WATER) in orderings:
                    for (OldGold, Kools, Chesterfields, LuckyStrike, Parliaments) in orderings:
                        if Englishman is red:  # Constraint 2
                            if Spaniard is dog: #3
                                if coffee is green: #4
                                    if Ukranian is tea: #5
                                        if imright(green, ivory): #6
                                            if OldGold is snails: #7
                                                if Kools is yellow: #8
                                                    if milk is middle: #9
                                                        if Norweigian is first: #10
                                                            if nextto(Chesterfields, fox): #11
                                                                if nextto(Kools, horse): #12
                                                                    if LuckyStrike is oj: #13
                                                                        if Japanese is Parliaments: #14
                                                                            if nextto(Norweigian, blue): #15
                                                                                return (WATER, ZEBRA)

zebra_puzzle()
```

### Refactor to a generator

```
import itertools


def imright(h1, h2):
    "House h1 is immediately right of h2 if h1-h2 = 1"
    return h1 - h2 == 1


def nextto(h1, h2):
    "Two houses are next to each other if they differ by 1"
    return abs(h1 - h2) == 1


def zebra_puzzle():
    "Return a tuple (WATER, ZEBRA) indicating their house numbers."
    houses = first, _, middle, _, _ = [1, 2, 3, 4, 5]
    orderings = list(itertools.permutations(houses)) # Constraint 1

    return next((WATER, ZEBRA) 
            for (red, green, ivory, yellow, blue) in orderings
            for (Englishman, Spaniard, Ukranian, Japanese, Norweigian) in orderings
            for (coffee, tea, milk, oj, WATER) in orderings
            for (OldGold, Kools, Chesterfields, LuckyStrike, Parliaments) in orderings
            for (dog, snails, fox, horse, ZEBRA) in orderings
            if Englishman is red  # Constraint 2
            if Spaniard is dog #3
            if coffee is green #4
            if Ukranian is tea #5
            if imright(green, ivory) #6
            if OldGold is snails #7
            if Kools is yellow #8
            if milk is middle #9
            if Norweigian is first #10
            if nextto(Chesterfields, fox) #11
            if nextto(Kools, horse) #12
            if LuckyStrike is oj #13
            if Japanese is Parliaments #14
            if nextto(Norweigian, blue) #15
            )

zebra_puzzle()
```

### Eliminating unnecessary work

As it's written now, a lot of unnecessary work is being performed. For example, the `if Englishman is red` clause occurs after the five `for` loops, but we already know the answer after the second `for` loop. Thus, we can move this `if` statement up and eliminate a lot of possible combinations because subsequent `for` loops will only iterate over combinations when the Englishman is assigned to the Red house. Doing this for the rest of the conditional statements produces the following:

```
import itertools


def imright(h1, h2):
    "House h1 is immediately right of h2 if h1-h2 = 1"
    return h1 - h2 == 1


def nextto(h1, h2):
    "Two houses are next to each other if they differ by 1"
    return abs(h1 - h2) == 1


def zebra_puzzle():
    "Return a tuple (WATER, ZEBRA) indicating their house numbers."
    houses = first, _, middle, _, _ = [1, 2, 3, 4, 5]
    orderings = list(itertools.permutations(houses)) # Constraint 1

    return next((WATER, ZEBRA) 
            for (red, green, ivory, yellow, blue) in orderings
            if imright(green, ivory) #6
            for (Englishman, Spaniard, Ukranian, Japanese, Norweigian) in orderings
            if Englishman is red  # 2
            if Norweigian is first #10
            if nextto(Norweigian, blue) #15
            for (coffee, tea, milk, oj, WATER) in orderings
            if coffee is green #4
            if Ukranian is tea #5
            if milk is middle #9
            for (OldGold, Kools, Chesterfields, LuckyStrike, Parliaments) in orderings
            if Kools is yellow #8
            if LuckyStrike is oj #13
            if Japanese is Parliaments #14
            for (dog, snails, fox, horse, ZEBRA) in orderings
            if Spaniard is dog #3
            if OldGold is snails #7
            if nextto(Chesterfields, fox) #11
            if nextto(Kools, horse) #12
            )

zebra_puzzle()
  => (1 , 5) # we get a result in less than a second, as
             # opposed to hours!
```

By thinking of a better design, we were able to create a refined version of the function that was _much_ faster!

### Timing the refined function call

If we're analytical, we can determine the exact timing of this function, using the `time` module:

```
import time

def timer():
    t0 = time.perf_counter()
    zebra_puzzle()
    t1 = time.perf_counter()
    return t1-t0

print(timer())
  => 0.0005532450000000008
```

But we can do better by generalizing this function to handle any function:

```
import time

def timedcall(fn):
    t0 = time.perf_counter()
    fn()
    t1 = time.perf_counter()
    return t1-t0

print(timedcall(zebra_puzzle))
```

We can make it even more useful by allowing arguments to be passed into the function, along with returning the result of the function call with the time.

```
def timedcall(fn, *args):
    t0 = time.perf_counter()
    result = fn(*args)
    t1 = time.perf_counter()
    return t1-t0, result

print(timedcall(zebra_puzzle))
  => (0.0005047809999999993, (1, 5)) 
```

The above function is taking advantage of two things:
* Passing in a variable number of arguments with the `*` operator. When passing in the arguments, they get assigned to a tuple that is later unpacked when passing it into the function call: `fn(*args)`.
* Passing in `fn` as a argument. This is taking advantage of functions as first-class objects. This allows us to:
  * 1. Control _what_ happens by passing the function name in (which can be any function)
  * 2. And control _when_ it happens, by calling it later on, in the body of the function.

This allows us to perform the timing calculation by executing `zebra_puzzle` from within the timing function. In contrast, passing in `zebra_puzzle()` won't work, because it will pass the _result` of the function call and hence the timing won't work:

```
# won't work because the function has already been executed
# by the time it's passed into timedcall. We need to delay
# the function call
timedcall(zebra_puzzle()) 
```

### Programming as an experimental enterprise

Us moving into performing timings on functions has shifted us from programming as a mathematical pursuit to an experimental, empirical one. The problem with us performing one measurement above is that all measurements have _errors_. We can counter this by performing repeated experiments or measurements. Repeated measurements provide the following benefits:

* Reduce the chance an external events affects the measurement (unless all measurements would be affected by a systematic error).
* Reduce randomness
* Reduce errors

So now we can add functionality to our program to generate `n` repeated measurements and some basic analytics of the results:

```
def timedcall(fn, *args):
    "Call function with args; return the time in seconds and result."
    t0 = time.perf_counter()
    result = fn(*args)
    t1 = time.perf_counter()
    return t1-t0, result


def timedcalls(n, fn, *args):
    "Call function n times with args; return the min, avg and max time."
    times = [timedcall(fn, *args)[0] for _ in range(n)]
    return min(times), average(times), max(times)


def average(numbers):
    "Return the average (arithmetic mean) of a sequence of numbers."
    return sum(numbers) / float(len(numbers))


print(timedcalls(1000, zebra_puzzle))
```

The only problem with this approach is how do we determine the number of times we should repeat the function call. If the function runs fast, we may want `n` to be a large number; if it takes a long time, then `n` will be smaller. Another approach we can take it to have `timedcalls` work with a set number of runs, `n`, or up to a total time of `n` seconds, depending on if we pass an `int` or `float` to the function.

Here's my solution:

```
def timedcalls(n, fn, *args):
    """Call fn(*args) repeatedly: n times if n is an int, or up to n seconds if n
    is a float; return the min, average and max time."""
    if isinstance(n, int):
        times = [timedcall(fn, *args)[0] for _ in range(n)]
    else:
        times = []
        total_time = 0.0
        while total_time < n:
            function_runtime = timedcall(fn, *args)[0]
            times.append(function_runtime)
            total_time += function_runtime

    return min(times), average(times), max(times)
```

And here's a refactored version based on Norvig's solution. Using `sum` allows us to get rid of the counter variable.

```
def timedcalls(n, fn, *args):
    """Call fn(*args) repeatedly: n times if n is an int, or up to n seconds if n
    is a float; return the min, average and max time."""
    if isinstance(n, int):
        times = [timedcall(fn, *args)[0] for _ in range(n)]
    else:
        times = []
        while sum(times) < n:
            function_runtime = timedcall(fn, *args)[0]
            times.append(function_runtime)

    return min(times), average(times), max(times)

```

### Aspects of a Program

When we're designing a program, we're thinking at multiple levels, or aspects, of the program:

* Correct: Is the program correct? Does it implement what we want it to do?
* Efficient: Does it run in a reasonable amount of time. It may be correct, but we don't want it to run for hours like our initial zebra solution.
* Debugging: As we're building a program, we're building all sorts of scaffolding to make it run, that we may not need later.

The resulting program has all three aspects interleaved throughout. Wouldn't it be nice if we could separate out each of these components so they stay distinct? **This idea is called Aspect-Oriented Programming.**

![Aspects of Programming](https://github.com/paulghaddad/dotfiles/blob/master/images/design_of_computer_programs_course/aspects.png)

It is more of an ideal as we'll never reach complete separateness. But we should always be thinking of how we can separate out each of the aspects from the others.

What we currently need to do to our program is insert `count +=1` statements inside the `for` and `if` statements to generate a statistic for the _debugging_ aspect. Not that this involves two different aspects and we want to avoid interleaving the  `count` statements in the code that implements the _correctness_ aspect of the program.

While can can't avoid the interleaving for now and keep the concise generator expression, we can't make the `count` statements as unobtrusive as possible by adding one-letter function names each time we invoke `orderings`:

```
def zebra_puzzle():
    "Return a tuple (WATER, ZEBRA) indicating their house numbers."
    houses = first, _, middle, _, _ = [1, 2, 3, 4, 5]
    orderings = list(itertools.permutations(houses)) # Constraint 1

    return next((WATER, ZEBRA) 
            for (red, green, ivory, yellow, blue) in c(orderings)
            if imright(green, ivory) #6
            for (Englishman, Spaniard, Ukranian, Japanese, Norweigian) in c(orderings)
            if Englishman is red  # 2
            if Norweigian is first #10
            if nextto(Norweigian, blue) #15
            for (coffee, tea, milk, oj, WATER) in c(orderings)
            if coffee is green #4
            if Ukranian is tea #5
            if milk is middle #9
            for (OldGold, Kools, Chesterfields, LuckyStrike, Parliaments) in c(orderings)
            if Kools is yellow #8
            if LuckyStrike is oj #13
            if Japanese is Parliaments #14
            for (dog, snails, fox, horse, ZEBRA) in c(orderings)
            if Spaniard is dog #3
            if OldGold is snails #7
            if nextto(Chesterfields, fox) #11
            if nextto(Kools, horse) #12
            )


def instrument_fn(fn, *args):
    c.starts, c.items = 0, 0
    result = fn(*args)
    print(f"{fn.__name__} got {result} with {c.starts} iters over {c.items} items")
```

We're also defining a new function, `instrument_fn` to track the starts of an iteration as well as the number of items we got through.

### Practice with Generator Functions

```
# yield the sequence 0 -> 1 -> -1 -> 2 -> -2...

# My solution
def all_ints():
    i = 0
    while True:
        if i == 0:
            yield i
            i += 1
        elif i > 0:
            yield i
            i = -i
        elif i < 0:
            yield i
            i = -i + 1

# Refactored solution
def all_ints_refactored():
    i = 0
    yield i

    while True:
        i += 1
        yield i
        yield -i
```

### For Loops - the inner details

In general, Python calls the "thing" that you can iterate over in a for-loop an iterable:

```
# items is an iterable
for x in items:
  print(x)
```

This is what Python does under the hood on every for loop:

```
for x in items:
  print(x)

# convert items to an iterable
it = iter(items)

# call next on the iterable until the StopIteration exception is raised
try:
  while True:
    x = next(it)
    print(x) # perform the operation inside your for-loop
except StopIteration:
  pass
```

### Finishing up the zebra puzzle by implementing the counting function

```
def instrument_fn(fn, *args):
    c.starts, c.items = 0, 0
    result = fn(*args)
    print(f"{fn.__name__} got {result} with {c.starts} iters over {c.items} items")


def c(sequence):
    """Generate items in sequence; keeping counts as we go. c.starts is the
    number of sequences started; c.items is the number of items generated."""
    c.starts += 1
    for item in sequence:
        c.items += 1
        yield item
```

### Summary of the lessons from the Zebra Puzzle

* Created a concept inventory
* Refined the ideas
* Choose the simplest implementation
* Do a back of the envelope calculation to estimate how long it will take
* Refining the code as necessary to make it faster
* Building tools: timing and counts
* Separation of aspects to keep the code as **clean** as possible

## Cryptoarithmetic

### Problem Definition and how humans solve these problems

Cryptoarithmetic is a type of puzzle where you have letters that stand for even or odd numbers, and your goal is to determine the numbers that stand for each letter. For example:

```
ODD + ODD = EVEN
```

In this case, `EVEN` _must_ start with `1` because the highest numbers `ODD` and `ODD` can be are 999. In addition, we know that the `N` of the last number _must_ be even, because by definition, two odd numbers added together are even. 

So this is how humans would solve cryptoarithmetic problems: they will continue to make inferences based on the rules of arithmetic.

### Developing a solution

**1. Back of the envelope**

One possible way we could design a solution to this problem is to first define all the rules of arithmetic, such as carry digits, etc. However, this is a complex solution. Not only would figuring out and coding all the rules of arithmetic be complex, but we also have other operators such as subtraction and division to contend with.

Instead, what we want is a shortcut to will allow us to get rid of the complexity.

One possible solution that we can analyze on the back of an envelope is a brute-force solution: we will try all possibilities. There are 10 digits and all permutations of the digits are `10! ~ 3 million`. This isn't too much! Thus, it is feasible for us to continue with this approach. Ideally, a solution space in the thousands would be better, but we'll get to a solution in the realm of minutes, which is okay.

**2. Design**

So our design looks like this:

```
Design:

  - Represent the calculation as a string: "ODD + ODD == EVEN"
  - Fill in the string with all permutations of digits: such as "122 + 122 == 3435"
  - Evaluate if equation is true; if so, that is one solution to the problem
```

**3. Concept Inventory**

Concepts and how we'll represent them in code:

Concept | Representation
------------ | -------------
Equations: Original form with letters | String
Equations: Filled-in form with digits | String
Letters | Single-character strings ('D')
Digits | Single-character strings ('3')
Assignment: Letter -> Digit | Mapping or table 'D' -> '3' (we can use `str.translate()`)
Evaluation | `eval` `eval('2 + 2 == 3') # False`

### Translation Tables

We're going to use the [`str.maketrans()`](https://docs.python.org/3/library/stdtypes.html?highlight=maketrans#string.maketrans) function.

```
# static method on the str class
table = str.maketrans('ABC', '123')

table
  => {65: 49, 66: 50, 67: 51}

f = 'A + B == C'
translation = f.translate(table)
  => '1 + 2 == 3'

eval(translation)
  => True
```

### Implementing valid()

Here's the first pass at implementing `valid`:

```
def valid(formula):
    """
    Formula f is valid if it has no numbers with leading zero and evals true.
    """
    try: 
        return eval(formula) is True
    except ArithmeticError:
        return False
```

Note we want it to return `True` only if `eval(formula)` **is** `True`, not just truthy. Also, `ArithmeticError` is the parent class of `ZeroDivisionError` and allows us to catch a few other errors.

### Regular Expressions

Another thing we need to check for is invalid number syntax. While `3435` is valid, `0435` is not. We can add a check using regular expressions:

```
import re


def valid(formula):
    """
    Formula f is valid if it has no numbers with leading zero and evals true.
    """
    try: 
        return not re.search(r"\b0[0-9]", formula) and eval(formula) is True
    except ArithmeticError:
        return False
```

This returns `False` if the formula matches the regex starting with a word boundary, followed by a `0`, followed by any digit.

We want to check for this because the `eval` function will proceed with a number starting with a `0`:

```
# Only applies to Python 2

012 => refers to 10!
```

In Python 2, numbers with a preceding `0` are octal numbers (based ultimately on C). However, this will also raise an error in Python3, so this allows us to return `False` on cases like this instead. Now, if we see a leading zero, we just rule it out as a solution.

### Solving Cryptoarithmetic

We're first going to start at the top and outline how we'll solve this. We are assuming that we have a `fill_in` function that generates all possible combinations of numbers for the given formula. But before we do, we implement `solve`, which returns the first correct formula or `None`. I implemented this as a generator, while Norvig implemented it as a `for` loop.

```
# My solution
import re


def solve(formula):
    """
    Given a formula like 'ODD + ODD == EVEN', fill in digits to solve it.
    Input formula is a string; output is a digit-filled-in string or
    None.
    """
    # Find all combinations for the given formula
    formula_combinations = fill_in(formula)
    # Check each with valid and return the first one
    return next(f for f in formula_combinations if valid(f))

    # If none are found, return None


def fill_in(formula):
    "Generate all possible fillings-in of letters in formula with digits."
    # Assume it is implemented


def valid(formula):
    """
    Formula f is valid if it has no numbers with leading zero and evals true.
    """
    try: 
        return not re.search(r"\b0[0-9]", formula) and eval(formula) is True
    except ArithmeticError:
        return False

```

```
# Norvig's implemention of solve

def solve_norvig(formula):
    """
    Given a formula like 'ODD + ODD == EVEN', fill in digits to solve it.
    Input formula is a string; output is a digit-filled-in string or
    None.
    """
    for f in fill_in(formula):
        if valid(f):
            return f
```

### Implementing #fill_in

Let's start easy but designing a solution to `I + I = ME`.

1. First collect all the letters in the formula: `IME`

2. We need to replace the three letters by three _unique_ digits because the letters are unique:

For example:

```
IME =>
   123
   124
   129
   120
   132 # notice we're skipping combinations with non-unique values
   134
   etc
```

For this formula, there are 10 * 9 * 8 = 720 possible combinations. The 9 comes from the fact that the second digit must be one of 9 possible values since it can't be the first as the first; likewise for 8 possibilities for the third digit.

This is exactly what the `permutations` function does:

> r-length tuples, all possible orderings, no repeated elements

Now to create the `fill_in` function:

```
def fill_in(formula):
    "Generate all possible fillings-in of letters in formula with digits."
    # Find all unique letters in the formula; 
    letters = ''.join(set(re.findall(r'[A-Z]', formula)))
    
    # Iterate through all possible orderings, or permutations
    for digits in itertools.permutations('1234567890', len(letters)):
        # Create the translation table for the unique letters against the digits
        table = str.maketrans(letters, ''.join(digits))
        # Translate the formula
        yield formula.translate(table)
```

Note that we implemented this using a generator. That way, if a valid translation is found early, we don't waste time iterating through the rest of the permutations.

### Determine time to run examples

Next, we look at the performance of the problem with some examples:

```
import time

from cryptoarithmetic import solve


examples = """TWO + TWO == FOUR
A**2 + B**2  == C**2
A**2 + BE**2 == BY**2
X / X == X
A**N + B**N == C**N and N > 1
ATOM**0.5 == A + TO + M
GLITTERS is not GOLD
ONE < TWO and FOUR < FIVE
ONE < TWO < THREE
RAMN == R**3 + RM**3 == N**3 + RX**3
sum(range(AA)) == BB
sum(range(POP)) == BOBO
ODD + ODD == EVEN
PLUTO not in set([PLANETS])""".splitlines()


def timedcall(fn, *args):
    t0 = time.perf_counter()
    result = fn(*args)
    t1 = time.perf_counter()
    return t1-t0, result


def test():
    t0 = time.clock()
    for example in examples:
        process_time, result = timedcall(solve, example)
        print()
        print(f"{13*' '} {example}")
        print(f"{process_time} sec:   {result}")
        print(f"{time.clock() - t0} total time.")


test()
```

### Time profiling

To create a profile table containing where the time spent executing code occurs, and well as the total time spent in each, we can use the `cProfile` option while executing code on the command line:

```
$ python -m cProfile cryptoarithmetic.py
```

Or you can call this in a file:

```
import cProfile
cProfile.run('test()')
```

After profiling this, `valid` is the culprit, particularly the `eval` call inside it. This is the **Law of Diminishing Returns**. We must focus our efforts on the most significant parts of our code, not areas that are already fast. 

### Rethinking eval

Based on the law of diminishing returns, we must focus our efforts on `eval`. Working on anything else will give us marginal speed improvements.

Because `eval` is a built-in function, we can't modify its implementation to speed it up. Instead, there's two things we can do:

1. Make fewer calls to `eval`.
2. Make easier calls to `eval`.

Is there a way to break up what we give to `eval` to make it easier to execute, and hence, faster?

One way we could do this is with the strategy of **Divide and Conquer**:

```
# Call 1
eval('ODD + ODD') # substituting numbers for letters of course

# Call 2
eval('EVEN')
```

Unfortunately, there's no obvious way to divide this up, while making a difference on the total execution time.

We'll instead have to concentrate on making fewer calls. Three possible ways are to:

1. Call `eval` with one big formula.
2. Fill in and `eval` one digit at a time, stopping midstream if it won't work. This is the approach we used with the Zebra Puzzle, where we checked each iteration incrementally and stopped early if it didn't work.
3. `eval` the function once with parameters passed to a function.

The first approach _could_ work, but is probably not optimal. The second approach doesn't have an obvious way of working. For example, if you incrementally evaluate a digit, you won't know the answer until all digits are filled in, such as `EVEN -> 8V8N`

### Our approach to making fewer eval calls

Under the hood, `eval` has to do many complex operations. It first has to parse the string into a tree; it then does a code generation step where it loads the specific numbers into memory and perform the operations on them, eventually leading to an execution stage that results in a `True` or `False` response. This process in shown below.

![Eval](https://github.com/paulghaddad/dotfiles/blob/master/images/design_of_computer_programs_course/eval_operations.png)

When you think about it, parsing the string into the tree and then doing the code generation part is the same for every call, the only difference are the specific numbers used, in this case 123, 45 and 2!

So what we want is to do the general parts _once_ and then pass in the specific numbers with a function. Furthermore, we don't even need a name for this function, it can just be an unnamed function expression, or _lambda_.

```
YOU == ME ** 2    => function

params: Y            ME = 45 
        O            10*M + E = 45, etc.
        U
        M
        E

body:
 
    # Same function every time, but different params passed
    # in for every permutation
    def F(Y, O, U, M, E):
      return (100 * Y + 10 * O + U) == (10 * M + E) ** 2

lambda:

   f = lambda Y, M, E, U, O: (1*U+10*O+100*Y) == (1*E+10*M)**2

   f(1, 2, 3, 4, 5) => False
   f(2, 1, 7, 9, 8) => True
```

### Building this approach in code

1. `solve` function: will solve a formula, ie `YOU == ME ** 2`

2. `compile_formula` function: will take a string formula as input, ie `YOU == ME ** 2`, and return a lambda expression function: `f = lambda Y, M, E, U, O: (1*U+10*O+100*Y) == (1*E+10*M)**2`

3. `compile_word`: Part of `compile_formula`; will take a word like `ME` and return it to something like `10M + E`, or `==` and compile it into itself, `==`, and `2` and compile it into itself: `2`.

Here's my solution to `compile_word`:

```
    if not re.fullmatch(r'[A-Z]+', word):
        return word

    letters = list(word)

    compiled_word = ''
    for digit, letter in enumerate(reversed(letters)):
        compiled_word += str(10**digit) + '*' + letter
        if digit != len(letters) - 1:
            compiled_word += ' + '

    return f"({compiled_word})"
```

And here's a refactored version after seeing Norvig's approach:

```
def compile_word(word):
    """
    Compile a word of uppercase letters as numeric digits.
    E.g., compile_word('YOU') => '(1*U+10*O+100*Y)'
    Non-uppercase words unchanged: compile_word('+') => '+'
    """
    if str.isupper(word):
        letters = list(word)

        terms = [f"{10**digit}*{letter}" for digit, letter in enumerate(reversed(letters))]

        return f"({' + '.join(terms)})"
    else:
        return word
```

### Final faster solution

```
import itertools
import re


def compile_word(word):
    """
    Compile a word of uppercase letters as numeric digits.
    E.g., compile_word('YOU') => '(1*U+10*O+100*Y)'
    Non-uppercase words unchanged: compile_word('+') => '+'
    """
    if str.isupper(word):
        letters = list(word)

        terms = [f"{10**digit}*{letter}" for digit, letter in enumerate(reversed(letters))]

        return f"({' + '.join(terms)})"
    else:
        return word


def solve(formula):
    """
    Given a formula like 'ODD + ODD == EVEN', fill in digits to solve it.
    Input formula is a string; output is a digit-filled-in string or None.
    This version precompiles the formula; only one eval per formula.
    """
    f, letters = compile_formula(formula)

    for digits in itertools.permutations((1,2,3,4,5,6,7,8,9,0), len(letters)):
        try:
            if f(*digits) is True:
                table = str.maketrans(letters, ''.join(map(str, digits)))
                return formula.translate(table)
        except ArithmeticError:
            pass


def compile_formula(formula, verbose=False):
    """
    Compile formula into a function. Also return letters found, as a str, in the
    same order as params of function. For example: `YOU == ME**2' returns
    (lambda Y, M, E, U, O: (U+10*M)**2), 'YMEUO'
    """
    letters = ''.join(set(re.findall(r'[A-Z]', formula)))
    params = ', '.join(letters)
    tokens = map(compile_word, re.split('([A-Z]+)', formula))
    body = ''.join(tokens)
    f = f"lambda {params}: {body}"
    if verbose: print(f)
    return eval(f), letters
```

### Lesson Recap

Python features we discussed:

* List comprehensions
* Generator Expressions
* Generators
* Handling different types through Polymorphism: 
  * Example was `timed_calls(n, ...)`, where `n` could be an `int` or `float`, and we handled each differently. We also distinguished between the two types with the `isinstance` function.
* `eval`: map `str` -> Python object or function

Instrumentation features we discussed:
* timing: `time.clock()`
* counting function invocations: `c`

# Lesson 3 

This lesson is about tools. We're going to learn about some general tools and some specific tools. Specifically, we're going to discuss two in depth:

* Language
* Functions: these are more malleable than most other tools

## Regular Expressions Review

**Finding a substring in a string:**

```
s = "some long thing with words"
r = re.compile("word")

# #search scans the entire string
# while #match checks if the regex matches
# the beginning of the string

m = r.search(s)
m.start()

=> 21
```

**Find matches corresponding to a pattern**

Suppose we want to matches all strings for the sound a sheep makes (baa!, baaaaa!, etc):

```
r = re.compile("baa*!")
```

**Special character patterns:**

Special Character | Example | Match
------------ | ------------- | -------------
`*` | `a*` | `"", a, aa, aaa,...`
`?` | `a?` | `"", a` # exactly one optional character
`.` | `.` | `a, b, 7, !, etc` # does not match empty string or multi-character strings
`^` | `^b` | `ba, bb` # matches the beginning of the string
`$` | `a$` | `ba` # matches the end of the string

## Building a basic regular expression matcher engine

* This engine matches the special characters: `^`, `$`, `.`, `*` and `?`.
* See this [paper](http://www.cs.princeton.edu/courses/archive/spr09/cos333/beautiful.html) by Rob Pike for the basis of this approach.

```
def search(pattern, text):
    """
    Return True if pattern appears anywhere in text.
    """
    # If the pattern needs to start at the beginning, truncate the ^ and send to
    # match since match matches the pattern from the beginning of the text.
    if pattern.startswith("^"):
        return match(pattern[1:], text)

    # Otherwise, match any number of characters before the pattern when sending
    # to match
    return match('.*' + pattern, text)


def match(pattern, text):
    """
    Return True if pattern appears at the start of the text.
    """

    # Guard clause: Every string has at least an empty string, so this pattern will match all
    # strings.
    if pattern == "":
        return True
    # Guard clause: This pattern will only match if the text is the empty string.
    if pattern == "$":
        return text == ""

    # Now we need to deal with the special characters * and ?
    if len(pattern) > 1 and pattern[1] in "*?":
        # p is the text before the * or ?, op is * or ? and pat is the rest of
        # the pattern
        p, op, pat = pattern[0], pattern[1], pattern[2:]
        if op == "*":
            return match_star(p, pat, text)
        elif op == "?":
            if match1(p, text) and match(pat, text[1:]):
                return True

            return match(pat, text)

    # If the text doesn't match a special character, we'll recursively check if
    # the first character matches the first character of the text
    return match1(pattern[0], text) and match(pattern[1:], text[1:])


def match1(p, text):
    """
    Return True if first character of text matches pattern character p.
    """
    if not text: return False
    return p == "." or p == text[0]


def match_star(p, pattern, text):
    """
    Return True if any number of char p, followed by pattern, matches text.
    """
    return (match(pattern, text) or
            (match1(p, text) and
             match_star(p, pattern, text[1:])))

```

## Language

In this unit, we'll cover language. 

For example, Python itself is a language, and it has a syntax for:
* statements
* expressions
* formatting strings
* classes, including operator overloading: `+` acts differently with `int`s versus other data types.

You can go one step further and define your own domain-specific language.

This unit will cover:
* What is a language?
* What is a grammar?
* Difference between a compiler and interpreter.
* How to use languages as a design tool.

## Regular Expressions

To make sense of regular expressions, we must describe the possible grammars, and then what are the possible languages those grammars correspond to:

**Grammar:** A description of a language.

**Language:** A set of strings

```
# Grammar:
a*b*c*
a+b?

# Language:
abc
aaabcc
b
""
cccccc
```

The problem with grammars as written above is that they are long and difficult to work with. Thus, we're going to write them in an alternate, compositional form in an API;

**API:** Application Programming Interface. The interface a programmer uses.

We will create a series of function calls in this API that will describe the grammar of a regular expression.

Grammar    |      Function    |    Example of using function  | Character sets
------------ | ------------- | ------------- | -------------
literal | lit(s)  |  lit('a')   | {a}   
sequence | seq(x, y)  |  seq(lit('a'), lit('a'))   | {ab} (a and b)
alternate | alt(x, y)  |  alt(lit('a'), lit('a'))   | {a, b} (a or b)
star (any number) | star(x)  |  star(lit('a'))   | {"", a, aa, aaa, ...}
oneof | oneof(c)  |  oneof('abc')   | {a, b, c}
eol (end of line) | eol  |  eol   | {""} *
dot (any character) | dot  |  dot   | {a, b, c, ...}

* For example, we can use `seq(lit('a'), eol)` which matches `{a}`.

## Specifications

Of course, we'd use the python module `re` if we really wanted to use regular expressions, but for our purposes, we want to use regular expressions to show what it's like to build a language processor.

The functions we'll create:

1. `search(pattern, text) => 'str'`

This function will return a string, which will be the earliest match for the pattern. If there's more than one match at the same location, it will be the longest of those (greedy).

Example:

```
search('def', 'abcdef') => 'def'
```

2. `match(pattern, text) => 'str'`

Similar behavior to `search`, but the pattern must match at the _start_ of the text.

```
match('def', 'abcdef') => None
match('def', 'def fn(x)') => 'def'
```

From this, we'll build a suite of tests to ensure our functions implement this behavior:

```
import pytest


def test_search():
    a,b,c = lit('a'), lit('b'), lit('c')
    abcstars = seq(star(a), seq(star(b), star(c)))
    dotstar = star(dot)
    assert search(lit('def'), 'abcdefg') == 'def'
    assert search(seq(lit('def'), eol), 'abcdef') == 'def'
    assert search(seq(lit('def'), eol), 'abcdefg') is None
    assert search(a, 'not the start') == 'a'
    assert match(a, 'not the start') is None
    assert match(abcstars, 'aaabbbccccccccdef') == 'aaabbbccccccccdef'
    assert match(abcstars, 'junk') == ''
    assert all(match(seq(abcstars, eol), s) == s for s in 'abc aaabbccc aaaabcccc'.split())
    r = seq(lit('ab'), seq(dotstar, seq(lit('aca'), seq(dotstar, seq(a, eol)))))
    assert all(search(r, s) is not None for s in 'abracadabra abacaa about-acacia-flora'.split())
    assert all(match(seq(c, seq(dotstar, b)), s) is not None for s in 'cab cob carob cb carbuncle'.split())
    assert not any(match(seq(c, seq(dot, b)), s) for s in 'crab cb across scab'.split())
```

### Concept Inventory

* pattern (or regular expression)
* text
* result
* partial result
* control over iteration

What do we mean by control over iteration?

Some matches are easy. In the example below, we can just iterate across the text to check for the pattern.

```
pattern: 'def' 
text: 'abcdef'
result: 'def'
```

But with variable matches, we will have to vary our iteration. We may only have to iterate over 1 'a', or 2 'a', etc, before we can iterate over the 'b'. The same thing will happen when dealing or alternative matches, such as `a|b => alt(a, b)`.

```
pattern: 'a*b+'
text: 'aaab'
API call: seq(star(lit(a)), plus(lit(b)))
```

This difficulty is resolved if we make a good choice about how to represent partial results. They are best represented by a set of remainders:

```
text: 'aaab'

after matching first 'a': 'aab'
after matching second 'a': 'ab'
after matching third 'a': 'b'
```

Thus, we can define another function that will return these set of remainders for us:

```
matchset(pattern, text) => set of remainders

matchset(star(lit('a')), 'aaab') => {'aaab', 'aab', 'ab', 'b'}
```

## Building matchset

* `components` splits out a pattern into at most three elements. For example, if our pattern is `seq(star(lit(a)), plus(lit(b)))` or `a*b+`, then `x` is `star(lit(a))`, `y` is `plus(lit(b))` and `op` is `seq`.

```
def matchset(pattern, text):
    """
    Match pattern at start of text; return a set of remainders of text.
    """
    null = frozenset()

    op, x, y = components(pattern)
    if 'lit' == op:
        return set([text[len(x):]]) if text.startswith(x) else null
    elif 'seq' == op:
        return set(t2 for t1 in matchset(x, text) for t2 in matchset(y, t1))
    elif 'alt' == op:
        return matchset(x, text) | matchset(y, text) # union of these matched sets
    elif 'dot' == op:
        return set([text[1:]]) if text else null
    elif 'oneof' == op:
        return set([text[1:]]) if text.startswith(x) else null
    elif 'eol' == op:
        return set(['']) if text == '' else null
    elif 'star' == op:
        return (set([text]) |
                set(t2 for t1 in matchset(x, text)
                    for t2 in matchset(pattern, t1) if t1 != text))
    else:
        raise ValueError(f"unknown pattern: {pattern}")


def components(pattern):
    "Return the op, x, and y arguments; x and y are None if missing."
    x = pattern[1] if len(pattern) > 1 else None
    y = pattern[2] if len(pattern) > 2 else None
    return pattern[0], x, y
```

## Filling out the API

Now we can create the API for all the different matchers we need:

```
def lit(string):
    return ('lit', string)

def seq(x, y):
    return ('seq', x, y)

def alt(x, y):
    return ('alt', x, y)

def star(x):
    return ('star', x)

def plus(x):
    return seq(x, star(x))

def opt(x):
    return alt(lit(''), x)

def oneof(chars):
    return ('oneof', tuple(chars))

dot = ('dot',)
eol = ('eol',)
```

## Review of our progress so far

Right now, we have designed the public-facing API in the following way:

**Public API**

Two high-level API methods:

```
match(pattern, text) => '....' | None
search(...pattern, text) => '....' | None
```

Along with smaller API methods that are passed into `match` and `search`:

```
lit(s)
alt(x,y)
seq(x, y)
...
```

**Internal API**

We've only designed `matchset`:

```
matchset(pattern, text) => {'...', '...'} # set of remainders

# match + remainder = text
```

`matchset` is only used privately once the public-facing methods are called by the user.

Now we just need to build out the two main public methods, `match` and `search`.

## Building out match and search

```
def match(pattern, text):
    "Match pattern against start of text; return longest match found or None."
    remainders = matchset(pattern, text)
    if remainders:
        shortest = min(remainders, key=len)
        # we can do the following since the match must start at the start of the
        # text
        return text[:len(text) - len(shortest)]


def search(pattern, text):
    "Match pattern anywhere in text; return longest earliest match or None."
    for i in range(len(text)):
        m = match(pattern, text[i:])
        # we can't just do if m because the empty string may be the match and
        # that's Falsey. So we need to explicitly compare against None.
        if m is not None:
            return m
```

## Compiling

Summary of how a language interpreter works. 

For regular expressions, we have **patterns**, such as `(a|b)+`, which define a **language**, which is a set of strings: `{a, b, ab, ba,..}`, that are defined by the pattern. Then, we have **interpreters**, such as `matchset`, that takes in a pattern and text, and returns the matched string:

```
matchset(pattern, text) => {...}
```

We say that `matchset` is an interpreter because it takes a description of the language, namely a pattern as a data structure, and operates over that pattern.

Here's the current definition of `matchset`:

```
def matchset(pattern, text):
    """
    Match pattern at start of text; return a set of remainders of text.
    """
    null = frozenset()

    op, x, y = components(pattern)
    if 'lit' == op:
        return set([text[len(x):]]) if text.startswith(x) else null
    elif 'seq' == op:
        return set(t2 for t1 in matchset(x, text) for t2 in matchset(y, t1))
    elif 'alt' == op:
        return matchset(x, text) | matchset(y, text) # union of these matched sets
    elif 'dot' == op:
        return set([text[1:]]) if text else null
    elif 'oneof' == op:
        return set([text[1:]]) if text.startswith(x) else null
    elif 'eol' == op:
        return set(['']) if text == '' else null
    elif 'star' == op:
        return (set([text]) |
                set(t2 for t1 in matchset(x, text)
                    for t2 in matchset(pattern, t1) if t1 != text))
    else:
        raise ValueError(f"unknown pattern: {pattern}")
```

There's an inefficiency here. The pattern is static, yet we're checking it against the case statement every time it's called.

There's another tool we can use, a **compiler**, that will do this work all at once at the start of the program. When the pattern is first defined, we determine the components of the pattern so we don't have repeat that every time we apply the pattern to the text.

Let's look at the differences. 

With an interpreter, every time we want to run the program against a text, we have to call `matchset`, passing in the pattern and new text:

```
matchset(pattern, text_1) => {....}

matchset(pattern, text_2) => {....}

...
```

However, with a compiler, we split this work up:

```
# Step 1: Compilation

# this is only done once for a pattern!
compile(pattern) => c # c is a compiled object

# Step 2: Execution

c(text_1) => {...}
c(text_2) => {...} 
``` 

We compile the pattern once and can then use the returned compiled object against any number of texts, while not having to evaluate the pattern every time.

Let's focus on how to convert our interpreter to a compiler for the first `if` statement:

```
# Interpreter

def matchset(pattern, text):
    """
    Match pattern at start of text; return a set of remainders of text.
    """
    op, x, y = components(pattern)
    if 'lit' == op:
        return set([text[len(x):]]) if text.startswith(x) else null

# Compiler

def lit(x):
    return lambda text: set([text[len(x):]]) if text.startswith(x) else null
```

So instead of evaluating the text against the pattern and returning a set of matches, `lit` returns a function that does the work of evaluating text against a pattern. As soon as we construct a literal, rather than return a tuple, it returns a function from the text to the result that `matchset` _would have_ given us.

## Example compiler usage

To get a feel of how this works, here's a sample of using it:

```
=> pat = lit('a')
pat # lambda function
=> pat('a string')
set(['a string'])

=> pat2 = plus(pat)
pat2 # lambda function
=> pat2('aaaaab')
set(['b', 'ab', 'aaab', 'aaaab', 'aab'])

# we're now calling the pattern directly, instead of calling matchset
matchset(pat2, 'aaaab') # interpreter style
```

Instead of passing `pat2` into `matchset`, which would require it to figure out that `plus` is the top-level pattern and `lit` is the embedded pattern.

We're now calling the pattern directly when compiling. `pat2` is a composition of functions, where each function does directly what it wants to do, it doesn't have to look up what it should do.

## Different styles of compilers

To go back to our description of how a compiler works. While an interpreter has patterns that describe the language, in a compiler, there's two sets of descriptions to deal with.

```
# description of what the patterns look like
compile(pat)

# description of what the compiled code looks like
=> c
c(text)
```

In our program, the compiled code will consist of a composition of Python functions. There's other possibilities though. C-compilers often generate machine code for the machine you're running on. There's also an intermediate step between machine code and functions: virtual machines. This has its own set of instructions that are portable across different machines. Java and Python both use this approach.

We can actually see this by importing the Python `dis` package:

```
>>> import dis
>>> dis.dis(lambda x, y: sqrt(x**2 + y**2))
  1           0 LOAD_GLOBAL              0 (sqrt)
              2 LOAD_FAST                0 (x)
              4 LOAD_CONST               1 (2)
              6 BINARY_POWER
              8 LOAD_FAST                1 (y)
             10 LOAD_CONST               1 (2)
             12 BINARY_POWER
             14 BINARY_ADD
             16 CALL_FUNCTION            1
             18 RETURN_VALUE
>>>
```

## Building our Compiler

**Step 1:** Make `lit` a function:

```
null = frozenset()

def lit(x):
    return lambda text: set([text[len(x):]]) if text.startswith(x) else null
```

**Step 2:** Make `seq` a function

This is the original from `matchset`:

```
elif 'seq' == op:
        return set(t2 for t1 in matchset(x, text) for t2 in matchset(y, t1))
```

We need to create a function, `seq`, that will return a function that will operate on `x` and `y`. While we could use the set comprehension from the original, we can do it in a more functional style. What we're really trying to do is form a union of sets.

```
return lambda text: set.union(set1, set2)
```

Now, what are the sets?

We first apply `x` to the text, and this will give us a set of remainders. 

```
return lambda text: set.union(x(text))
```

And for each of the remainders, we want to apply `y` to it. We are _mapping* `y` to each set of remainders, and then union all those together.

```
return lambda text: set.union(map(y, x(text)))
```

But `union` does not take a collection, but rather arguments, such as `a`, `b`, and `c`. We can turn the collection into a list of arguments for `union`:

```
return lambda text: set.union(*map(y, x(text)))
```

So now we have `lit` and `seq` built!

```
null = frozenset()

def lit(x): return lambda text: set([text[len(x):]]) if text.startswith(x) else null

def seq(x, y): return lambda text: set().union(*map(y, x(text)))
```

## Building `alt` in the compiler

`alt` is fairly simple because we can write it in terms of `lit`, which we already have:

```
def alt(x, y): return lambda text: x(text) | y(text)
```

## Building the rest of the pattern functions

Now, we can can build the rest of the functions:

```
null = frozenset()


def lit(x): return lambda text: set([text[len(x):]]) if text.startswith(x) else null


def seq(x, y): return lambda text: set().union(*map(y, x(text)))


def alt(x, y): return lambda text: x(text) | y(text)


def oneof(chars): return lambda text: set([text[1:]]) if (text and text[0] in chars) else null


dot = lambda text: set([text[:1]]) if text else null


eol = lambda text: set(['']) if text == '' else null


def star(x):
    return lambda text: (set([text]) | set(t2 for t1 in x(text) if t1 != text
                                            for t2 in star(x)(t1)))
```

## Implementing the match function to process text with the compiler

The `match` function is fairly simple. It takes in a pattern and text and calls the pattern (which are functions) with the text, returning a set of remainders. Since we want to return the longest match, we'll choose the _shortest_ remainder.

```
def match(pattern, text):
    "Match pattern against start of text; return longest match found or None."
    remainders = pattern(text)
    if remainders:
        shortest = min(remainders, key=len)
        return text[:len(text)-len(shortest)]
```

## Recognizer and Generator Tasks

Our program is a **recognizer task** in that it takes in a `pattern` and `text`, and returns a substring of `text` if it matches or `None`. It's called a recognizer because we're recognizing whether the preface of `text` is in the language defined by the pattern.

```
# Recognizer Task

match(pattern, text) => substring | None
```

There's another task, called a **Generator**, in which we take in a pattern, and generate the entire language defined by that pattern:

```
# Generator Task

gen(pattern) => L

# Example

Pattern:
(a|b)(a|b)

Defines a language of four strings:
{aa, ab, ba, bb}

gen((a|b)(a|b)) => {aa, ab, ba, bb}
```

We could also generate infinite sets with the Generator Task:

```
gen(a*) => {, a, aa, aaa, aaaa,...} 
```

How do we represent this infinite set? We could do one of two things:
* Use a generator to iterate through an infinite set.
* Limit the length of the sequence to `n`.

We'll choose the latter approach.

To build the Generator Task, we'll take the compiler approach. Rather than write a function, `generate`, we'll have the generator be compiled into the patterns:

```
# pat: compiled function, that takes in the set of
# possible range of lengths that we want to retrieve

pat({int}) => {strings}

# Example:
pat = a*

pat({1,2,3}) => {a, aa, aaa}
```

## Building the Compiler portion of the Generator Task

The way the compiler works is that the constructor for each of the patterns takes some arguments and returns a function that matches the protocol that we've defined for the compiler.

The protocol is that each compiled function will take in a set of numbers that the possible lengths we're looking for, `Ns`, and return a set of strings.

```
lambda Ns: set_of_strings
```

## Implementing the functions comprising the compiler

Let's first look at `lit`:

```
def lit(s): return lambda Ns: set([s]) if len(s) in Ns else null
```

If the literal string is `hello`, and `hello` has 5 letters _and_ 5 is one of the numbers in the range `Ns`, then we'll return a set consisting of the string itself, otherwise `null`.

So we can implement `lit`, `alt` and `oneof`:

```
null = frozenset([])


def lit(s): return lambda Ns: set([s]) if len(s) in Ns else null


def alt(x, y): return lambda Ns: x(Ns) | y(Ns)


def oneof(chars): return lambda Ns: set(chars) if 1 in Ns else null
```

## Implementing the rest of the functions

And here's the entire set of functions needed for the compiler portion of the Generator Task:

```
null = frozenset([])


def lit(s): return lambda Ns: set([s]) if len(s) in Ns else null


def alt(x, y): return lambda Ns: x(Ns) | y(Ns)


def star(x): return lambda Ns: opt(plus(X))(Ns)


def plus(x): return lambda Ns: genseq(x, star(x), Ns, startx=1)


def oneof(chars): return lambda Ns: set(chars) if 1 in Ns else null


def seq(x, y): return lambda Ns: genseq(x, y, Ns)


def opt(x): return alt(epsilon, x)


dot = oneof("?")


epsilon = lit("") # The pattern that matches the empty string
```

## Compiler Optimizations

Remember there's two parts to a compiler. First, there's the part where we're defining the language. So, for example, when we call `lit` with a string, `s`, we're creating a function that will be used to do work every time we call it later on. So you can essentially break down each function into two parts:

Anything on the right of the lambda is work that's done _every_ every time, while anything on the left of the lambda is stuff done only once.

```
def lit(s): return lambda Ns: set([s]) if len(s) in Ns else null
```

But notice that `set([s])` doesn't depend on the input to the lambda, `Ns`. It's the same everytime we call the lambda because `s` is always going to be the same--this is wasteful.

So we can pull this out and do this work at compile time, rather than every time we call the resulting function. 

Here's the resulting function after pulling out the precomputation:

```
def lit(s):
    set_s = set([s])
    return lambda Ns: set_s if len(s) in Ns else null
```

This is called a _lifting_ operation that prevents us from repeating unnecessary work every time we call the compiled function. This is one of the advantages of a compiler, and that you can move repeated work into a single compile step that's done once.

## Genseq

`seq` is a function that takes in two patterns and returns a function. This function in turn takes a list of numbers and returns a set of text that matches. `seq` is delaying the calculation by generating a function that _can do_ the calculation at a _later time_.

```
seq(x, y) ->
  fn(Ns) -> {txt}
```

In contrast, `genseq` performs the calculation _immediately_. It takes in two patterns and a list of numbers and returns the matching text.

```
genseq(x, y, Ns) -> {txt}
```

What do we know about `genseq` in terms of the patterns `x` and `y` and the set of possible numbers, `Ns`? 

We'll need to call `x` with _some_ set of numbers: `x(Nx) -> {txt}`.

And then we'll need to call `y` with _some_ set of other possible numbers: `y(Nx) -> {txt}`. 

And then we'll concatenate them together, making sure the length of the text generated by x and y doesn't exceed the allowable set `Ns`.

Let's move on to understanding what the values of `Nx` and `Ny` can be:

`Ns` can either be a dense set or spare set:

```
Ns = 0, 1, 2, ..., 10 # dense
Ns = 10 # sparse
```

Regardless if `Ns` is a dense or sparse set, this only constrains `Nx` such that it has to be less than 10.

Now taking `x(Nx)` and `y(Ny)`, there are two ways we can generate the overall text:

1. For each `x(Nx)` that comes back, we can generate the `y(Ny)` matches.

2. We can generate the `x(Nx)` and `y(Ny)` matches independently and then combine them together and see if they match up.

We're going to go with approach #2.

So we know that `Nx` and `Ny` can be any size up to the maximum `Ns`. When we combine the two together, we in turn need to make sure this doesn't exceed the maximum either.

Case when `Ns` is `0..10` inclusive.

x(N0-10)    |      y(N0-10)    |    Combined resulting text  | Keep?
------------ | ------------- | ------------- | -------------
a | b | a+b | Yes
abb | ab | abb + ab | Yes 
abcdegh | abccced | abcdegh + abccced | No

Here's a first implementation of `genseq` using this approach:

```
def genseq(x, y, Ns):
    """
    Generate all concatenated sequences of x and y in the range up Ns inclusive
    that are within the range NS.
    """
    Nss = range(max(Ns) + 1)
    return set(m1 + m2
               for m1 in x(Nss)
               for m2 in y(Nss)
               if len(m1 + m2) in Ns)
```

However, upon further inspection, although its results are correct when it returns, it doesn't _always_ return.

We can see if in terms of our recursive patterns:

```
x+ = xx*  seq(x, x*)
plus(lit('a')) -> a, aa, aaa,...

# But consider this case
a = lit('a')
pat = plus(opt(a)) -> a, aa, aaa...
```

The issue lies with `opt`. While `plus(opt(a))` could generate the possible texts `a, aa, aaa...`, it could also match on one or more of the empty strings an infinite number of times. Even though we'll call `pat` with a finite sequence of `Ns`, such as `pat({1, 2, 3})`, and won't have a problem with the non-optional part, `a, aa, aaa...`, we will have a problem with the optional part, `'', ' a', '     aaa'...`. Our algorithm could pick an infinite number of empty strings before it picks an `a`, and we'll go on forever.

We want to avoid picking the empty string every time through and instead make progress and choose something each time through.

## Induction

How do we prevent our function from entering an infinite loop? We have to check all our cases where we can have recursion and eliminate any possibility for infinite recursion.

There are two possible cases where regular expressions have the possibility of infinite recursion:

* `star`
* `plus`

But since `star` is defined in terms of `plus`, we really just have to fix `plus` to not have infinite recursion.

`plus` is defined as:

```
x+ = xx* = plus(opt(x))
```

So for example, when we choose the first `x`, if we choose the empty string, the following `x*` is also defined in terms of `x+`, so we're not making progress. We have a recursive call that's defined in terms of itself.

In order to make sure that a recursion terminates, we must have some **induction** where we're reducing _something_. In this case, what we need to reduce is our set, `Ns`. One way to guarantee this happens is when we're generating the `x` followed by the `x*`, we need to make sure the initial `x` generates at least one character. Then, when we follow this by generating `x*`, we've reduced our inputs and have this inductive property: our set of `Ns` will be smaller by one each time. If we start off finite and reduce by 1 each time, we can guarantee it will eventually terminate.

Here's our change to `genseq` with `startx` specified:

```
def genseq(x, y, Ns, startx=0):
    """
    Generate all concatenated sequences of x and y in the range up Ns inclusive
    that are within the range NS.

    Tricky part: x+ is defined as: x+ = x x*
    To stop the recursion, the first x must generate at least 1 char,
    and then the recursive x* has that many fewer characters. We use startx=1
    to say that x must match at least 1 character.
    """
    if not Ns:
        return null
    xmatches = x(set(range(startx, max(Ns) + 1)))
    Ns_x = set(len(m) for m in xmatches)
    Ns_y = set(n-m for n in Ns for m in Ns_x if n-m >= 0)
    ymatches = y(Ns_y)
    return set(m1 + m2
               for m1 in xmatches
               for m2 in ymatches
               if len(m1 + m2) in Ns)

# we need to specify startx to avoid infinite recursion
def plus(x): return lambda Ns: genseq(x, star(x), Ns, startx=1)

# no need to specify startx because no infinite recursion is possible
def seq(x, y): return lambda Ns: genseq(x, y, Ns)
```

## Summary: Theory and Practice

What have we learned so far?

**Theory:**

* Pattern/grammar -> language
* Interpreters and compilers can operate over these grammars and language (only compilers are faster)

**Practice:**

* Regular expressions are useful for all sorts of problems and are a concise language for getting work done
* Interpreters, including compilers, are valuable tools. It's often more expressive and natural to describe a problem in terms of a native language that makes sense for the problem rather than in terms of Python code that may not make sense.
* Functions are more composable than other constructs. For example, expressions and statements can only be composed by the Python programmer. Functions can be composed dynamically: `f(g(x))`. Both `f` and `g` can be dynamically created and used.
* Functions provide control over time. We can divide work between now and later. Expressions and statements are immediately executed, whereas functions allow us to package up functionality and execute it whenever we want.

## Changing seq

One thing to note is that functions like `seq` and `alt` are binary. This means if we want to sequence four patterns, we must do the following:

```
seq(a, seq(b, seq(c, d)))
```

It would be much easier if we could instead do:

```
seq(a, b, c, d)
```

This is an excellent opportunity to refactor.

Before we start, we must consider all the consumers of `seq` and where it's used. There are two factors we'd like to break out: 

1. Is the change backward-compatible? If we make a change to `seq`, do all current consumers still work without needing to be changed? This is ideal because the change to `seq` would be local and we don't have to make changes throughout our program. This is a great property to have when refactoring. The current implementation of `seq` accepts two parameters. If we maintain this while allowing for an arbitrary number of arguments, then this refactoring would be backward-compatible.

2. Is the change internal or external? Internal means the change is inside `seq`. In general this should be backwards-compatible because the consumers shouldn't care about the internal implementation of `seq`, it will still accept the same number of arguments and provide the same behavior. External means we're changing the interface of the function and how it interacts with the outside world. 

![Refactoring](https://github.com/paulghaddad/dotfiles/blob/master/images/design_of_computer_programs_course/refactoring.png)

**Summary of our changes:**

We want the function to accept an arbitrary number of arguments. This will make it backwards-compatible, while allowing us to extend the function.

```
def seq(x, y)
def 
```

Likewise, what it returns should be backwards-compatible:

For the case of calling `seq(a, b, c, d)`, we'd prefer it to keep the return signature the same:

```
# case of matchset
('seq', a, b, c, d)
('seq', a, ('seq', b, ('seq', c, d))) # preferred
```

## Changing the function

Here's where we start:

```
def seq(x, y):
  return ('seq', x, y)
```

The easiest way to change this is to change the function signature, and use a conditional to return the old case (consisting of two arguments) or the new case (more than two arguments):

```
def seq(x, *args):
  if len(args) == 1:
    return ('seq', x, args[0])
  else:
    ... recursive case
```

Although it's not hard to do, we've made a lot of destructive changes to the internals of this function. In addition, we're going to start repeating ourselves because other functions, like `alt`, will require similar changes.

This violates the **Don't Repeat Yourself** Principle: DRY. We are making the same changes over and over again, and there's the possibility that we'll introduce bugs. There must be a better way.

Let's back up and ask ourselves what it is we're doing: _we are taking a binary function and transforming it to an n-ary function:

```
f(x, y)` => f'(x, ...)
```

There are different ways we could do this (edit the bytecode of `f`; edit the source string of `f`), but the best way would be to compose functions together: `f = g(f)`.

## Creating the n_ary function

Our end goal is to create a function, `n_ary`, that takes in `f`, which is a binary function that takes _exactly_ two arguments. `n_ary` should return a new function, `f2`, that can take _any_ number of arguments. 

```
f2 = n_ary(f)

# f2 can take in any number of arguments,
# three in this case
f2(a, b, c) = f(a, f(b, c))
```

Here's how we can build this composability:

```
# Write a function, n_ary(f), that takes a binary function (a function
# that takes 2 inputs) as input and returns an n_ary function. 

def n_ary(f):
    """Given binary function f(x, y), return an n_ary function such
    that f(x, y, z) = f(x, f(y,z)), etc. Also allow f(x) = x."""
    def n_ary_f(x, *args):
        return x if not args else f(x, n_ary_f(*args)
    return n_ary_f
```

## Using n_ary()

```
def n_ary(f):
    def n_ary_f(x, *args):
        return x if not args else f(x, n_ary_f(*args)
    return n_ary_f

def seq(x, y): return ('seq', x, y)

seq = n_ary(seq)
```

This pattern is so common in Python that it's called the **Decorator** pattern, and has a short-hand syntax:

```
@n_ary
def seq(x, y): return ('seq', x, y)
```

## Decorators and update_wrapper

There is one problem with using the decorator here. If you call `help(seq)` in the REPL here, it would return information on the `n_ary_f` function, because that's what's returned by the decorated call to `seq`. We can fix this by using the [functools#update_wrapper](https://docs.python.org/2/library/functools.html#functools.update_wrapper) function.

By calling `update_wrapper(n_ary_f, f)`, we're copying everything in `f` over to `n_ary_f`.

```
def n_ary(f):
    """Given binary function f(x, y), return an n_ary function such
    that f(x, y, z) = f(x, f(y,z)), etc. Also allow f(x) = x."""
    def n_ary_f(x, *args):
        return x if not args else f(x, n_ary_f(*args))
    update_wrapper(n_ary_f, f)
    return n_ary_f
```

Now, when we call `help` on `seq`, the proper function name is returned, along with any documentation. While not helpful in the actual execution of the program, it is extremely helpful when we're debugging.

However, if we use `update_wrapper` on every decorator, we'll actually be violating the DRY principle again because we'll have to repeat it for every decorator function!

One way to do this is to create a decorator function that wraps all decorators. Here's a picture of how it looks. Note the black arrows indicate where we'll need to use `update_wrapper` to update the information of the decorated functions.

![Summary of Decorated Functions](https://github.com/paulghaddad/dotfiles/blob/master/images/design_of_computer_programs_course/decorators.png)

And here's the actual implementation of `decorator`:

![Decorated Funtion Implementations](https://github.com/paulghaddad/dotfiles/blob/master/images/design_of_computer_programs_course/decorated_decorators.png)

## Memoization

When you have a function that makes repeated calls to other functions, particularly recursive functions, if the result of a function call is always the same, you should a cache to store values for faster lookup. Calculating the fibonacci sequence is a great example:

```
def fib(n):
  if n in cache:
    return cache[n]

  cache[n] = result = ...
  return result
```

This is the general structure of using a cache for a function. You'll first check to see if `n` is in the cache, and if so, return it. Otherwise, calculate the result and then store it in the store for future use.

The only issue with our program is that many functions will likely need cached, and implementing the cache for each function would be repeating ourselves. This is a great use case for a decorator.

We will implement a decorator, `memo`, for use with any function:

```
@decorator
def memo(f):
  ...
```

As long as the function result being stored is not trivial, using this decorator will speed up any function because a table lookup is faster than calculating a result: _you speed up 100% of the computations that you don't make!_

Our implementation is below. We used a `try-except` pattern here, but in Python you always have two choices. You can first ask for permission using a conditional: _are the args in the cache?_

Or you can use a `try-except` pattern to ask for forgiveness afterwards.

```
@decorator
def memo(f):
    """Decorator that caches the return value for each call to f(args).
    Then when called again with same args,  we can just look it up."""
    cache = {}
    def _f(*args):
        try:
            return cache[args]
        except KeyError:
            cache[args] = result = f(*args)
            return result
        except TypeError:
            # some element of args can't be a dict key
            return f(args)

    return _f
```

We chose the `try-except` pattern because we'd need to handle the `TypeError` anyway because some args are not hashable.

**Hashable/Unhashable Objects**

Consider the following program:

```
d = {}
x = 42
x in d => False
y = [1, 2, 3]
y in d => TypeError - Unhashable type list
```

The reason we get this error is because the key for a dictionary must be hashable because Python computes the hash value for `y`. But there is no hash code for a list because a list is _mutable_.

The reason Python enforces unhashable keys for dicts is as follows:

Suppose we had a key: `y = [1, 2, 3]`. If we put `y` in a dictionary, Python will use a hash function to store this key. For simplicity, it just sums up the numbers in the list: `10`. This will be the hashed key when looking up the value. However, since `y` is a list and is mutable, you can mutate `y`: `y[0] = 10`. Then the original hashed function's value, `6`, would not match the updated value of `y`: `[10, 1, 2]`.

Programming languages either allow or disallow the programmer mutating a key. Python takes the stance of disallowing unhashable keys from going into the dictionary in the first place. Other languages allow for this modification, and the resulting issues down the road.

## Measuring the performance improvement by memoizing

We'll want to measure the performance gains by introducing memoization. We'll want a baseline measured by calling the function without `memo`, and then add `memo` and measure the performance improvement. There are two things we can measure:

* Speed of execution
* Number of function calls

Both are good to do, but for our purposes we'll measure the latter because it will be more dramatic. We can extract this into yet another decorator, `countcalls`:

```
@decorator
def countcalls(f):
    "Decorator that makes the function count calls to it, in callcounts[f]."
    def _f(*args):
        callcounts[_f] += 1
        return f(*args)
    callcounts[_f] = 0
    return _f

callcounts = {}
```

Using this memoization reduces the call counts for n = 30 from 2.6 million+ to just 59!

## Types of Tools

* Debugging: Doesn't end up in your final program, but allows you to develop your program faster. Example: `countcalls`; `trace`.
* Performance: Doesn't give you more power, but makes your program faster. Example: `memo`.
* Expressiveness: Helps you say more in your language. Example: `n_ary`.

## trace

`trace` is a tool to see the execution of a program. We want the output of trace to show the function calls and return values:

![Trace Output](https://github.com/paulghaddad/dotfiles/blob/master/images/design_of_computer_programs_course/trace_output.png)

And here's the implementation:

```
@decorator
def trace(f):
    indent = '   '
    def _f(*args):
        signature = '%s(%s)' % (f.__name__, ', '.join(map(repr, args)))
        print('%s--> %s' % (trace.level*indent, signature))
        trace.level += 1
        try:
            result = f(*args)
            print('%s<-- %s == %s' % ((trace.level-1)*indent, signature, result))
        finally:
            trace.level -= 1
        return result
    trace.level = 0
    return _f

@trace
def fib(n):
    if n == 0 or n == 1:
        return 1
    else:
        return fib(n-1) + fib(n-2)

fib(6)
```

Resulting output:

```
--> fib(6)
   --> fib(5)
      --> fib(4)
         --> fib(3)
            --> fib(2)
               --> fib(1)
               <-- fib(1) == 1
               --> fib(0)
               <-- fib(0) == 1
            <-- fib(2) == 2
            --> fib(1)
            <-- fib(1) == 1
         <-- fib(3) == 3
         --> fib(2)
            --> fib(1)
            <-- fib(1) == 1
            --> fib(0)
            <-- fib(0) == 1
         <-- fib(2) == 2
      <-- fib(4) == 5
      --> fib(3)
         --> fib(2)
            --> fib(1)
            <-- fib(1) == 1
            --> fib(0)
            <-- fib(0) == 1
         <-- fib(2) == 2
         --> fib(1)
         <-- fib(1) == 1
      <-- fib(3) == 3
   <-- fib(5) == 8
   --> fib(4)
      --> fib(3)
         --> fib(2)
            --> fib(1)
            <-- fib(1) == 1
            --> fib(0)
            <-- fib(0) == 1
         <-- fib(2) == 2
         --> fib(1)
         <-- fib(1) == 1
      <-- fib(3) == 3
      --> fib(2)
         --> fib(1)
         <-- fib(1) == 1
         --> fib(0)
         <-- fib(0) == 1
      <-- fib(2) == 2
   <-- fib(4) == 5
<-- fib(6) == 13
```

## One more debug tool: disabled

We'll add one more debug tool to our kit: `disabled`. This tool will implement the Identity function: it returns the function provided to it as an argument.

```
def disabled(f):
  return f
```

The purpose of this decorator is to allow you to selectively turn off some of your other tools when you're done using them.

After you reload your program, trace will be equal to `disabled` and no longer trace.
```
def disabled(f):
  return f

@trace
def f():
  ...

trace = disabled
```

## Languages

Sometimes it's nice to program by wishing something were true, such as calling a function that you wish was implemented and proceed as if it was. In the example below, we're wishing `fib(n-1)` was implemented.

```
def fib(n): ...fib(n-1)...
```

Other times, is helpful to say, _I wish I had the language I want_, and proceed as if you did.

For example, suppose we want to create a language to perform algebraic computations:

```
y + (3 + x)
```

Unfortunately, we can't use regular expressions in this case because of the problem of an arbitrary number of  balanced parentheses. We need another option: **context-free languages**. These are more general than the regular languages.

## Writing Grammar

The difficulty in parsing an algebraic formula is parsing it to have `m` and `x` together, and not `x` and `b`, within the parentheses:

```
(m * x) + b
```

I want to see an expression in the following format:

```
... +- ... +- ...
```

All multiplication/division should be contained inside the `...`.

We need to write a grammar that defines the language of these expressions:

* Grammar: A description; finite in length and easy to write.
* Language: Set of all possible strings that the grammar describes.

Our grammar could be the following:

`Exp => Term[+-]Exp | Term`: Exp is reduced to `Term[+-]Exp` (the recursive case) OR `Term` (the base case), and can describe the following language:

```
a + b
a + b + c
a
```

In turn, we can define the grammar of `Term`, which we know encompasses multiplication and/or division.

`Term => [*/]`

Here's the grammar in its entirety:

```
Exp     => Term [+-] Exp | Term
Term    => Factor [*/] Term | Factor
Factor  => Funcall | Var | Num | [(] Exp [)]
Funcall => Var [(] Exps [)]
Exps    => Exp [,] Exps | Exp
Var     => [a-zA-Z_]\w*
Num     => [-+]?[0-9]+([.][0-9]*)?
```

We now need something that understands this format. Let's use wishful thinking and imagine that we have a function that could take this format and turn it into something we can use in a parser.

Here's the function, `grammar`, that will give us this grammar, `G`, and allow us to use it to parse expressions:

```
G = grammar(r"""
Exp     => Term [+-] Exp | Term
Term    => Factor [*/] Term | Factor
Factor  => Funcall | Var | Num | [(] Exp [)]
Funcall => Var [(] Exps [)]
Exps    => Exp [,] Exps | Exp
Var     => [a-zA-Z_]\w*
Num     => [-+]?[0-9]+([.][0-9]*)?
""")
```

The first question to ask ourselves is what do we want this object, `G`, to look like? One possibility is for it to be a dictionary. The keys are the terms to the left of the arrows, and the values are object representations of the items on the right.

Here's our attempt:

```
G = {
  'Exp': (['Term'], '[+-]', 'Exp'], ['Term']),
  'Term': (['Factor'], '[*/]', 'Term'], ['Factor'])
}
```

Since the order of the terms matter, we won't make this a set, but rather a sequence, a tuple in this case. The right-hand side will always be a tuple of alternatives. Each element of the tuples will be a sequence, represented as lists. Each element of the list is an atom. The atoms can either be the name of a category that's defined on the left of the arrow, or a regular expression that will match actual characters.

Overall, this was a good example of starting with wishful thinking and writing our grammar in an easy to understand format, _and then_ translating it to something the computer can understand.

We can now write a function that will convert our grammar description into an actual dictionary:

```
def grammar(description):
    """Convert a description to a grammar."""
    G = {}
    for line in split(description, '\n'):
        lhs, rhs = split(line, ' => ', 1)
        alternatives = split(rhs, ' | ')
        G[lhs] = tuple(map(split, alternatives))
    return G


def split(text, sep=None, maxsplit=-1):
    "Like str.split applied to text, but strips whitespace from each piece."
    return [t.strip() for t in text.strip().split(sep, maxsplit) if t]

G = grammar(r"""
Exp     => Term [+-] Exp | Term
Term    => Factor [*/] Term | Factor
Factor  => Funcall | Var | Num | [(] Exp [)]
Funcall => Var [(] Exps [)]
Exps    => Exp [,] Exps | Exp
Var     => [a-zA-Z_]\w*
Num     => [-+]?[0-9]+([.][0-9]*)?
""")

# Result of G
G =>
{'Exp': (['Term', '[+-]', 'Exp'], ['Term']),
 'Exps': (['Exp', '[,]', 'Exps'], ['Exp']),
 'Factor': (['Funcall'], ['Var'], ['Num'], ['[(]', 'Exp', '[)]']),
 'Funcall': (['Var', '[(]', 'Exps', '[)]'],),
 'Num': (['[-+]?[0-9]+([.][0-9]*)?'],),
 'Term': (['Factor', '[*/]', 'Term'], ['Factor']),
 'Var': (['[a-zA-Z_]\\w*'],)}
```

One thing to note is while we can easily parse an expression like `m*x+b`, we don't deal with whitespaces properly. So `m * x + b` would not work for us. Our grammar, `G`, above, did not factor in or allow spaces anywhere. Some grammars allow whitespace while others do not. Our function would be more useful if we can specify whether or not we allow whitespace.

```
def grammar(description, whitespace=r'\s*'):
    """
    Convert a description to a grammar. Each line is a rule for a non-terminal
    symbol; it looks like this:
        Symbol => A1 A2 ... | B1 B2 ... | C1 C2 ...
        where the right-hand side is one or more alternatives, separated by the
        '|' sign. Each alternative is a sequence of atoms, separated by spaces.
        An atom is either a symbol on some left-hand side, or it is a regular
        expression that will be passed to re.match to match a token. Notation
        for *, +, or ? not allowed in a rule alternative (but ok within a
        token). Use '\' to continue long lines. You must include spaces or tabs
        around '=>' and '|'. That's within the grammar description itself. The
        grammar that gets defined allows whitespace between tokens by default,
        specify '' as the second argument to grammar() to disallow this (or
        supply any regular expression to describe allowable whitespace between
        tokens).
    """
    G = {' ': whitespace}
    description = description.replace('\t', ' ') # no tabs
    for line in split(description, '\n'):
        lhs, rhs = split(line, ' => ', 1)
        alternatives = split(rhs, ' | ')
        G[lhs] = tuple(map(split, alternatives))
    return G


def split(text, sep=None, maxsplit=-1):
    "Like str.split applied to text, but strips whitespace from each piece."
    return [t.strip() for t in text.strip().split(sep, maxsplit) if t]

G = grammar(r"""
Exp     => Term [+-] Exp | Term
Term    => Factor [*/] Term | Factor
Factor  => Funcall | Var | Num | [(] Exp [)]
Funcall => Var [(] Exps [)]
Exps    => Exp [,] Exps | Exp
Var     => [a-zA-Z_]\w*
Num     => [-+]?[0-9]+([.][0-9]*)?
""")
```

## Defining the Parser

Here's the function signature we desire for the function handling the parsing of the expressions, using our grammar:

```
parse(symbol, text, G) => return a single remainder
```

We want it to return a single remainder, not a set like we did for the regular expression matcher. The author of the grammar, `G`, should make it non-ambiguous so there's a single result returned from evaluating each symbol.
For example, say our `exp` is as follows:

```
Exp => Term [+-] Exp | Term
```

For our symbol `Exp`, we'll evaluate `Term [+-] Exp | Term` as alternatives in left to right order. If we can parse the first alternative `Term [+-] Exp`, then we'll commit to that and not explore the other alternative, `Term`. This will be the single remainder that we'll return. 

Consider the following example. If we wanted to parse the expression, `a + 3`, we could write our grammar one of two ways:

```
Term [+-] Exp | Term
Term | Term [+-] Exp
```

However, only the first one will allow us to parse this correctly since we're committing to a single result. The second version would only return `a`, and then we'd stop. We wouldn't even consider parsing the term + the expression. So it's up to the author of the grammar to write rules in the correct order so the longest terms are returned first. 

So this is different from our regex functions from earlier. Those are known as **recognizers**; they told us yes or no whether a string was part of a language. Our **parser** is different. In addition to telling you if a string is part of the language, it also gives us an internal tree structure of the expression.  

![Parser Tree Structure](https://github.com/paulghaddad/dotfiles/blob/master/images/design_of_computer_programs_course/parser_trees.png)

So instead of returning a single remainder, we actually want our `parse` function to return both the **tree** and the **remainder**.

```
parse(symbol, text, G) => (tree, remainder)
```

So for example:

```
parse('Exp', 'a * x', G) =>
(['Exp', ['Term', ['Factor', ['Var', 'a']],
  '*',
 ['Term', ['Factor', ['Var', 'x']]]]], '')
```

All this is really saying is we have an `a` in the first element, followed by the `*` sign, and ending with an `x` in the third element. Also, there's no remainder as we've parsed the whole string. There's a bunch of intermediate parts, but that's just the way the grammar is defined. 

The other thing we have to consider is the case where the parser fails. We can go with the convention of returning `(None, None)`.

## Building the Parser Function

Now we move to implementing the `parser` function. There's four cases we need to consider:

* Parse a symbol: Such as the `Exp` keyword. To do this, we have to look at the symbol in the grammar, `G`. We'll write a subroutine, `parse_atom` to handle this.
* Parse a regular expression: Such as `[+-]`. A regular expression is a type of atom, so we'll write a subroutine, `tokenizer`, to handle this (inside `parse_atom`), along with the built-in `re.match` to recognize these regular expressions.
* Parse a tuple of alternatives: Such as `([...], [...])`. A tuple of alternatives is what you get when you look up the symbol in the grammar. Because this is simple, we can just make it part of `parse_atom`.
* Parse a list of atoms representing a sequence: Such as `[.., .., ..]`. We'll create a subroutine, `parse_sequence`, to handle this.

Here's the entire function with explanation:

```
def parse(start_symbol, text, grammar):
    """
    Example call: parse('Exp', '3*x + b', G).
    Returns a (tree, remainder) pair. If remainder is '', it parsed the whole
    string; failure if remainder is None. This is a deterministic PEG parser, so
    rule order (left-to-right) matters. Do 'E => T op E | T', putting the
    longest parse first; don't do 'E => T | T op E'.
    Also, no left recursion allowed: don't do 'E => E op T'
    """

    # First define the tokenizer. Two jobs, handle whitespace before the token.
    # Then build up a regular expression that will parse the appropriate amount
    # of whitespace (some, all, none). And then parse off whatever was defined
    # by the atom we look at next.
    tokenizer  = grammar[' '] + '(%s)'

    # We go through a sequence of atoms. We'll try to parse an atom one at a
    # time, appending the tree to the result each time. Note that we update the
    # `text` variable each time through the loop as the remainder of the
    # previous atom.
    def parse_sequence(sequence, text):
        result = []
        for atom in sequence:
            tree, text = parse_atom(atom, text)
            if text is None: return Fail
            result.append(tree)
        return result, text

    # Handles two cases. If the atom is in the grammar, we map it into a tuple
    # of alternatives. For each alternative, we try to parse and if we have a
    # successful match, we return a built-up tree structure and the remainder.
    # If we exhaust the alternatives and don't match anything, we return Fail.
    # Otherwise, if the atom is not in the grammar, then it must be a regular
    # expression. We take the tokenizer and insert the atom, matching it against
    # the text. If there's no match, we Fail, otherwise, we pull out the
    # matching part, and take the rest of the text after the match, returning a
    # tuple of these two items. This is the only part of the code that advances
    # the text.
    def parse_atom(atom, text):
        if atom in grammar: # Non-terminal: tuple of alternatives
            for alternative in grammar[atom]:
                tree, rem = parse_sequence(alternative, text)
                if rem is not None: return [atom]+tree, rem
            return Fail

        else: # Terminal: match characters against start of text
            m = re.match(tokenizer % atom, text)
            return Fail if (not m) else (m.group(1), text[m.end():])

    # Body of parse
    return parse_atom(start_symbol, text)

Fail = (None, None)
```

## Speeding up the parser

One issue is that we're actually doubling the work when evaluating alternatives, such as `Exp => Term [+-] Exp | Term`. If we have a long single expression, we'll first evaluate it against `Term [+-] Exp`. We'll parse `Term` as part of this. But if this alternative eventually fails, we'll move on to the second alternative, `Term`, and have to parse the long expression all over again. We've doubled the amount of work. It's even worse than this as other smaller pieces will be evaluated over and over again. So this is really inefficient.

What we'd like to do is fix our parser so that when we've done the work of evaluating an atom, say `Term`, we don't have to do it a second time.

We already built a tool to handle this: `@memo`! And it's super easy to implement:

```
    def parse_sequence(sequence, text):
        result = []
        for atom in sequence:
            # Here's the spot of our inefficient code
            tree, text = parse_atom(atom, text)
            if text is None: return Fail
            result.append(tree)
        return result, text

    # Thus, we just have to decorate this function
    @memo
    def parse_atom(atom, text):
        if atom in grammar: # Non-terminal: tuple of alternatives
            for alternative in grammar[atom]:
                tree, rem = parse_sequence(alternative, text)
                if rem is not None: return [atom]+tree, rem
            return Fail

        else: # Terminal: match characters against start of text
            m = re.match(tokenizer % atom, text)
            return Fail if (not m) else (m.group(1), text[m.end():])
```

We only have to decorate `parse_atom` with our `@memo` decorator, a tool we already built!

This is another reason why `parse_sequence` and `parse_atom` are internal functions to `parse`. If there we're internal to `parse`, we couldn't memoize anything because `parse` take three arguments, the last of which is a dictionary, which is not hashable and thus wouldn't work with `@memo`. However, `parse_atom` takes two strings, both of which are hashable and can be memoized. We get around this by making the dictionary a variable that `parse_atom` knows about but doesn't take in as an argument.

## Verifying our grammar

Finally, here's a function that verifies our grammar:

```
def verify(G):
    """Verify the grammar is correct."""
    lhstokens = set(G) - set([' '])
    rhstokens = set(t for alts in G.values() for alt in alts for t in alt)
    def show(title, tokens): print(title, '=', ' '.join(sorted(tokens)))
    show('Non-Terms', G)
    show('Terminals', rhstokens - lhstokens)
    show('Suspects', [t for t in (rhstokens -lhstokens) if t.isalnum()])
    show('Orphans', lhstokens - rhstokens)
```

It shows us:
* Non-terminals: things on lhs
* Terminals: on rhs but not on lhs; these should be the regular expressions
* Suspects: looks like it's the name and _should_ appear on lhs but doesn't. Likely a spelling issue.
* Orphans: Appear on lhs but not on rhs. They are useless because they are defined but not used anywhere.

## Lesson 3 Summary

The goal of this lesson was to teach a little about **language theory** but even more than this was to give you a tool, and to show how these tools are built and how to use them.

Other important points of the lesson:

* **Tools:** how to build useful tools; how to recognize what they are and how to apply them to _components_ of a domain.
  * **Language:** The ability to define the language you want and not have to settle for the language Python gives you.
    * **Grammars** that describe a language.
    * **Interpreters** that interpret them.
    * **Compilers** that interpret but do it faster.
  * **Functions:** Much more powerful than statements because functions are composable. If you want to reuse a statement, you can only copy and paste.
    * Composing functions: a function is a single object used in multiple places. When you change it, it's updated every location it's used.
    * Decorators
    * Functions as objects
    * Patterns of using functions






