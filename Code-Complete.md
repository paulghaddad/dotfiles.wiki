* [Getting Started](#getting-started)
* [Complexity](#complexity)


# Getting Started

## Accidental and Essential Difficulties

* Fred Brooks: No Silver Bullets
* Distinction between Accidental and Essential Difficulties. This is based on the philosophical distinction between accidental and essential properties. Essential properties are properties a thing must have in order to be a kind of that thing. Accidental properties are properties a thing just happens to have, and that do not affect whether a thing is a type of a thing.
* For example, the engine is an essential property of a car, whereas if it's painted white is not.
* Brooks says that we have mostly attacked accidental difficulties in software development. For example, the migration of clunky programming languages such as assembly to better, modern ones was solved in the 80s. The accidental difficulty of fragmental tools that programmers had to spend a large portion of their day wrestling with was largely solved with modern tools such as IDEs.
* Brooks's point was that most of the difficulties we have attacked were accidental, and by the 80s, most had been solved, and what's left is dealing with essential difficulties.
* The essential difficulty of software development is working out all of the interdependencies, edge cases, in and outs and details of a highly connected software system. To make progress on this essential difficulty, we'll have to make progress on wrestling with these inter-connected, real-world concepts. Thus, improvements going forward will be slower.
* Looking back, he appears to be right. There haven't been any 10X improvements in the past few decades.

## Technology Knowledge vs. Principles Knowledge

* Technology Knowledge (accidental): Knowledge of a specific technology, such as a programming language. The downside is that this knowledge is short-lived. There is a half-life to this knowledge that's dependent on where you are on the technology adoption curve. The good thing about this knowledge is that it's relatively easily acquired while working on the job.
* Principles Knowledge (essential): This knowledge allows us to wrestle with interconnected, real-world concepts. It is much longer-lived. It makes sense to make an investment in this knowledge because it will be used throughout your career. However, it is not easily acquired on the job: you might be able to learn Java on the job (technology knowledge) but not how to write good programs in Java (principles knowledge). Acquiring principles knowledge requires you to reflect on how to get better, studying materials and discussing these topics with others.

This course is about Principles Knowledge.

## Defensive Programming

* Defensive programming is about doing practices that we would not have to do in an _ideal_ world, but since we don't live in such a world, we need to program in such a way that things don't work perfectly. Other programmers don't follow best practices or test their code, outside APIs don't work perfectly, etc.
* It is the recognition that programs will have problems and modifications and adapting appropriate development responses.
* It is recognizing the the shortest path from point A to point B is _not_ based on the unattainable ideal that no one will ever make mistakes. Rather, it is the recognition that mistakes will inevitably be made. And rather than pretend that we can go from A to B in a straight line, we must recognize problems early and correct them at low cost.
* Many of the topics in this course fall into the defensive programming category:
  * Complexity
  * Names
  * Pseudocode programming process
  * Assertions
  * Stepping through code in a debugger
  * Optimization
  * Error processing
  * Anticipating change
  * Testing

## Key topics of the course

* Defensive programming
* Complexity
* Design and complexity
* Naming
* Optimization
* Error processing
* Assertions
* Single-stepping
* Anticipating change
* High-quality routines
* Teamwork
* Pseudocode programming process
* Debugging

## Steve's Point of View

* Construction is the only activity that's guaranteed to be done. Thus it makes sense for it to be as high-quality as possible.
* Source code is often the only long-lasting, accurate description of the code itself. Other documentation or comments are either missing or quickly go out of date. Thus, it makes sense to make the code itself as easy to understand as possible.
* Good source code is created through literally thousands of tiny decisions--names, detailed design, error processing, comments, layouts, etc.
* If you don't construct the software well the first time, you won't get a chance to do it again. We tell ourselves we'll go back and fix it, but that almost never happens.
* This applies to all software development work, including work on existing systems. None of these practices is solely for green-field work. Most work is actually done on modifying or extending existing systems. The practices in this course apply equally to both types of work.
* If you work on any system, new or existing, strive to make it _better_ than you found it. Otherwise, entropy kicks in really fast. 

**Adopt the principle of leaving a section of code you're working on the same, or in most cases, better than you found it. Doing so will make the codebase stronger over time, improves over time, and is more maintainable. This is the ideal we should strive for.**

# Complexity


