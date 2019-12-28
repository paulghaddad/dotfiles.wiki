* [Getting Started](#getting-started)
* [Complexity](#complexity)
* [Design Tools for Managing Complexity](#design-tools-for-managing-complexity)
  * [The Importance of Design](#the-importance-of-design)
  * [Hierarchies](#hierarchies)
  * [Information Hiding](#information-hiding)
  * [Modularization](#modularization)
  * [Abstraction](#abstraction)
  * [Encapsulation](#encapsulation)

***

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

## The Primary Technical Imperative: Manage Complexity

* Dijkstra's 1972 Turing Award Lecture, _How Big is your Skull_, observed that it's not possible for programmers to store all the details of a modern program into their heads, they are just too complex.
* Programs have become even _more complex_ today, so this observation is even more true.
* The scale of programs changes dramatically as you move from the academic setting to the professional setting. Most programs at school are small and easily fit into your head, while almost none do in the real world.
* The strategy of keeping an entire program in your brain may work in school, but breaks down with real programs.
* Real programs will have a certain amount of _essential_ complexity that we will not be able to reduce.
* Thus, the goal is not to _eliminate_ complexity, but to _minimize the amount you have to deal with at any time_, especially the accidental kind.
* Accidental complexity is not the essential kind, which is inherent to the problem. Instead, it is not essential to the problem we're solving, and is part of the solution that we are adding above and beyond the essential complexity.

## Managing Complexity

* The number one cause of project failure is not the difficulty of the technical problem. Instead, it's poor requirements: poorly defined; ever-changing; ambiguous; missing. This is not a hard technical reason.
* The second cause is poor project planning and management. This is also not a hard technical reason.
* In those cases where a project struggles due to a hard technical reason, it's almost always complexity. The codebase is so complicated and so intertwined, that when someone makes a change in one part of the code, they cannot predict the side effects that will occur in other sections of the code. This is called **infinite defects mode**: making any change causes a number of defects in other parts of the codebase; for any defect we fix, we create at least one additional defect.
* Such code is called spaghetti code, brittle or fragile: they all mean complexity has gotten out of control, no one understands the codebase and progress will eventually come to a halt.
* **The single most important thing you do at the software construction level is managing complexity.**

## Using a two-pronged approach

* First prong: manage **essential complexity**, especially through design.
  * Divide program into manageable size chunks. Each chunk can be understood in its entirety by a programmer.
  * Divide the chunks so that we can safely _ignore_ other chunks when working on a particular chunk.
  * When working on a chunk, if we have to understand it and _then_ also be aware of side effects in other chunks, then we're going to lose the battle against complexity.
  * We typically do a better job of dividing programs into chunks, but not so well isolating them.
* Second prong: keep **accidental complexity** from needlessly proliferating. This is complexity that we do to ourselves by adding when building our solution.
  * Many developers are attracted to thorny, complex programs which leads to accidental complexity. We need to stay disciplined and avoid this natural tendency to seek complexity.

## Addressing complexity provides clarity

* Complexity cuts to the heart of many thorny issues:
  * Global data
  * Deep nesting
  * Coding Conventions
  * Design Guidance

### Global Data

* The typical argument for global data is that everything will need this data, so we'll have to unnecessarily pass it around and include it everywhere.
* The argument against is normally "it's just bad."
* This isn't really an argument. The real reason is tied to complexity. The issue is that you can't focus on a chunk because that chunk will interact with global data in some way, which lives _outside_ the chunk.
* It dramatically increases the amount of code that we have to keep in our minds when working on a chunk. It is directly counter to our goal of managing complexity. It makes the code harder to understand and thus more error-prone. Thus, we need to avoid global data.

### Deep Nesting

* Programmers can at best understand code nested three or less levels deep. It becomes much harder to understand when nesting extends more than three levels.
* When we get to more than three levels deep, we do something different: we test a conditional; we use extract method; refactor to pull out the loop or conditionals.
* The goal is not to eliminate complexity, but rather move it so we don't have to understand it all at once: _we are hiding it_.

### Coding Conventions

* Programmers are good at reading code that's in a style familiar to them, and bad at reading code in an unfamiliar style, _regardless_ of the details of the specific style. Those don't matter, it's the consistency in the style. The specific choices of the conventions are normally arbitrary.
* The key point is that it's not the details of the conventions that matter, but the _consistency_.
* It's not a good practice for developers to all code in their specific styles and then run their commits through a code beautifier to create a common style. This means no one is fluent in reading code for the overall project! This is a great example of accidental complexity.
* The benefits flow from everyone being able to read code fluently, and not have to use brainpower to resolve differences in styles that they write vs. they read.

### Design Guidance

* We should choose the simplest design that actually works. It should be the one that's simplest and easiest to understand. This is really help support managing complexity.
* Since managing complexity is our primary technical challenge, choosing the simplest design (to manage complexity) should take precedence over other technical challenges, such as elegance, scalable, addresses future needs.
* The main objective is **simple and easy to understand**.
* One objection is that the problem itself is so complex that the solution can't be simple. This is nonsense. The last thing we want to do is introduce yet _more_ complexity in our solution, particularly that of the accidental kind. It's even more important in an environment of great essential complexity to strive for simplicity and minimize extra accidental complexity.
* Furthermore, there are examples of extremely difficult technical projects with a lot of code that have applied this rule, such as the space shuttle with more than 25 million lines of code.

# Design Tools for Managing Complexity

## The Importance of Design

Design is the primary tool to combat essential complexity, and is comprised of:

* Hierarchies
* Information hiding
* Modularization
* Abstraction
* Encapsulation
* Cohesion
* Separation of concerns

Since design is non-deterministic for a particular problem, different designers will come up with wildly different designs. Research has shown that the amount of code to implement these different design can vary by a factor of 10! And the average programmer considers 1 design before coding. This is a scary combination because the first solution a person comes up with is not likely to be anywhere near the best design.

There is value is trying out multiple design approaches until you find one that is reasonably good. The key takeaway is to explore alternatives.

**Great designers try out and discard more design alternatives than average designers.**

Exploring different design approaches is even more important when you're facing a tight schedule. Ultimately implementing a design approach requiring 1x or 2x code volume vs. 10x will take _far_ less time in the long run. You can't afford to not take the time to consider different approaches.

### Importance of Heuristics

To come up with a good idea, it's helpful to come up with a lot of ideas. Furthermore, it's better to come up with multiple designs and _informally_ evaluate them instead of _rigorously_ evaluating a single design (which frequently occurs!).

## What is Design?

> Object-oriented design has been tied to a variety of complex languages. Instead of teaching people that OO is a type of design, and giving them design principles, people have taught that OO is the use of a particular tool. We can write good or bad programs with any tool. Unless we teach people how to design, the languages matter very little. The result is that people do bad designs with these languages and get very little value from them.

There is a huge distinction between programming _in_ a language versus programming _into_ a language. When a programmer is programming in a language, they are allowing the language to dictate what they do (usually whatever is obvious in that language or the path of least resistance). In contrast, when programming into a language, the person first designs in a language-independent way (how do I want to accomplish what I need to accomplish?), and then looks at the language mechanisms available, and finds a way to sensibly implement their design. You are not allowing the language to dictate your design, it is just a tool to implement your design.

Design benefits from an iterative process where you go through multiple approaches.

## Hierarchies

* A hierarchy is a tiered information structure with the most general, abstract representation of the information at the top of the hierarchy and we work our way down to more detailed, specified representations at lower levels.
* Hierarchies are an effective way to model or organize complex information. 
* Us humans are naturally inclined to use hierarchies. When asked to draw a house, we'll start with the most abstract, general representation and progressively add details.

There are several different hierarchies we can use:

* **Module hierarchy:** Structured programming through the use of function/method/routine calls (routines -> subroutines). We start with the most general purpose routines at the top of our hierarchy, and we work our way down to more specific, specialized routines at the lower levels of the hierarchy.
* **Class hierarchy:** We start with the most general, abstract representations at the top of the hierarchy, and work our way down to more detailed, specific classes at the lower levels of the hierarchy.

A hierarchy is doing its job when we can focus on a particular level of the hierarchy, while ignoring the details of lower levels. The complexity is still there, but the hierarchy allows us to ignore it at that moment in time. It works in the other direction as well. An effective hierarchy will allow us to work on a lower-level layer while ignoring all layers above it. 

You should constantly ask yourself whether a hierarchy is doing it job of managing complexity. When you are working on any layer, you should be able to totally focus on it without having details of other layers creep into your mind. 

## Information Hiding

The premise behind Information Hiding is not that we're _eliminating_ complexity, it's that we're _hiding_ it so we're not dealing with it all at once. 

When implementing Information Hiding, we use a specific procedure:

1. List design decisions that are likely to change. 
2. Design modules (class; module; function; etc) to hide those design decisions.
3. Design the interface to the module to be insensitive to changes inside the module. 

This isolates likely changes so they don't propagate outside the interface. **The goal is to hide complexity by only concerning ourselves with the interface, and not what lies behind the interface.** We are **localizing** changes, and even if there's a lot of changes that occur, they are much easier to implement because they don't affect the entire program. What makes a change expensive is when they affect the entire program, particularly ripple effects. By building stable interfaces, we are essentially building firebreaks where any potential ripple effects will stop.

Information Hiding is one of the few techniques that has indisputably proven its value in practice, _especially_ in evolutionary environments like agile, where the code is _expected_ to change. In these environments, we must proactively use Information Hiding to insert these firebreaks in our code.

Information Hiding is such a seminal idea, that the creators of structured programming and object-oriented programming pointed to Information Hiding as the basis of their ideas. They were created for the purpose of implementing this idea in practice.

### Information Hiding Example

In this example, we'll derive schemes for allocating unique object ids.

Scheme 1: Emphasis on convenience instead of information hiding (global variable):

```
int newId = ++g_MaxID;
```

There are several issues and limitations with this scheme:

* What if you want to reserve ranges of IDs for special purposes?
* What if you want to add an assertion that fires when you allocate more IDs than the maximum number you've anticipated?
* What if you want to log each ID as it's allocated to aid debugging?
* What if someone wants to change the class type to a string?
* What if someone wants to know which of two objects was created earlier (semantic coupling)? Someone trying to determine this will probably make the assumption that the object with the lower ID was created first and make use of this information. They are not making use of the intended allocation scheme (simply of unique IDs) and also using an unintended semantics that IDs are allocated semantically and make use of this while new functionality that _depends_ on this. If future work on the IDs invalidates this unintended assumption, then the code will break and be extremely hard to fix. Also note that the code doesn't break where the change is made (allocation of IDs) and instead breaks in a distant part of the codebase. 

Accesses to this global variable throughout our program will make these requirements difficult to implement.

Scheme 2:

* The design decision about how new IDs are allocated should be _hidden_:

```
newId = NewUniqueId();

....
// create a new function that hides this
// also, the global variable can only be accessed through the function
// and not throughout the program
TYPE_ID NewUniqueId() {
  return ++g_MaxId;
}
```

Since the IDs are allocated in one place, any of the limitations of the first scheme (logging; fire an assertion) are easily handled because allocation happens in _one_ place.

* The data type should also be hidden.

Otherwise, programmers will rely on the data type in making use of the ID, such as using comparison operators to compare two IDs that are integers. Using `TYPE_ID` hides this behind a custom type. Now, we're not encouraging programmers to use operations on the ID.

Also note that we are still using ONE line of code while hiding the implementation, having a simple implementation and allowing for ease of change and managing complexity!

### Favor read-time convenience over write-time convenience

* Code is read _many_ more times than it is written, from fixing defects, reading it for context on other work that their doing to modifying it.
* Consider whether write-time convenience is a false economy. Anytime we're justifying a practice where we're trading off read-time convenience for write-time convenience, it's almost always a bad idea. We need to favor read-time convenience.

## Modularization

* This idea is related to and based on information hiding.
* We should design our system as a set of black boxes. Modules should be well-defined, black boxes that can be easily replaced (plug and play units).
* If one component has been swapped out, other components of the system should be unaffected.
* The benefit of this principle is that you can consider _one_ component at a time, in isolation. This reduces the complexity you have to deal with.

## Abstraction

* First, understand that abstraction _is not the same_ as encapsulation!
* Abstraction allows you to look at a complex information structure in a simpler way, which is a powerful tool for managing complexity by ignoring details.
* Abstraction is present everywhere in real life. A house is an abstraction of many details and subcomponents. If we saw a house as a collection of nails, wood, etc, we'd be overwhelmed.
* The goal is the same in software: we should be able to create higher-level assemblages so we can ignore details when working with them. Programs should be written at the door and doorknob level, not the wood fiber and screw level.
* As yourself: "What is the real-world entity that's being represented here?". Try to push the concepts you're working with as close to their real-world counterparts as you can.

## Encapsulation

* Encapsulation is actually a more powerful concept than abstraction. Whereas abstraction says you are allowed to ignore details, encapsulation _prevents_ you from even looking at the details, even if you think you have a good reason to.
* We can't properly implement encapsulation in modern programming languages unfortunately because we can't actually prevent you from looking at the details.

### Encapsulation Example

You want to use `FunctionA` in the following class:

```
class Foo {
 // call initialize() before calling other functions
 int initialize()
 int FunctionA()
 int FunctionB()
 int FunctionC()
}
```

If you're unsure of how to use `FunctionA` from the documentation, your next likely step is to look at its details:

```
int FunctionA() {
  // check whether Initialize() has been called
  if (not AlreadyInitialized()) {
    Initialize()
  }

  // perform rest of FunctionA
}
```

Doing this has violated Encapsulation! Modern programming languages don't have support for properly implementing encapsulation (and preventing the behavior above). We should not be able to do this.

Despite the fact that the documentation in class `Foo` says we must call `Initialize` before calling `FunctionA`, our detailed reading of `FunctionA` supports the opposite. Thus, we start writing client code that doesn't call `Initialize` before `FunctionA` before we read that `FunctionA` does that for me.

```
// client code
Initialize()
FunctionA()

vs.

// client code
FunctionA()
```

This is called **programming through the interface**. Instead we want to **program to the interface**.

![Programming through vs. to the interface](https://github.com/paulghaddad/dotfiles/blob/master/images/code_complete/encapsulation.png)

This is very problematic. If you write code by ignoring the published interface (which should be more stable) and instead based on the details behind the interface, on the underlying implementation, then I'm writing code that is targeting to an implementation that is by definition able to change. The entire purpose of the interface is to allow us to change the underlying implementation without the interface changing.

Because the underlying code will likely change, this will break our client code's use of the interface. This pattern is quite common. Normally an interface we call doesn't explicitly comment on not doing something, but the underlying pattern remains the same: code that is written based on detailed knowledge of the underlying implementation is being written to a target that by definition is supposed to evolve and change. Thus, the writer of the client code is expected their code to eventually break.

### Without encapsulation, abstraction breaks down

* If we can't fully hide the implementation details through encapsulation, then people will make use of those details and as a result violate the assumptions of the interface. This means the real "interface" is no longer the documented interface.
* Instead, the de facto current (temporary) implementation is the interface.
* This is a recipe for future problems in the code.
* This introduces subtle **semantic coupling** between the client code and the implementation, which increases complexity.
* In our example above, someone in the future removes the `Initialize` functionality from `FunctionA` because it's clearly documented in the interface and thus _shouldn't_ introduce problems. But we've seen by programming through an interface, client code dependent on this implementation will break.
* Rule: It isn't abstract if you have to look at the underlying implementation to understand what's going on.
* This is actually business as usual in most projects. If the interface doesn't tell us how to use a class, a natural response is to read the implementation to learn how the class works.
* Instead, we need to do a much better job of focusing on creating interfaces other programmers can actually use without looking at their implementation. This will make our abstractions stronger and reduce semantic coupling.

## Focus more on interfaces

* While implementation clearly affects code quality, it is interfaces that affect the longevity, extendability, scalability, of a system.
* It is much better to have excellent interfaces, even more so than great implementation. Most programmers focus more on implementation code, and it would be much better for them to focus on great interfaces followed by great implementation behind those interfaces.

## Cohesion

* Each routine or class should do exactly one thing, and do that thing entirely.
* Cohesion allows us to chunk our programs in our mind and reduce complexity. We can manipulate a chunk as a whole entity.
* If a chunk isn't cohesive, our brain has to think of it as a chunk plus some deltas.
* A difficulty in creating a clear name is often a sign of poor cohesion. If so, back up and really think about the design of the routine and what it's supposed to do.

## Separation of Concerns

* Separate the program into areas of concern.
* This tends to work best at higher levels of design, such as decomposition into sub-systems. Areas of concern tend to be business rules, UI, database other large area.
* This tends to be unenforceable through language constructs. But if we program _into_ a language, we can use coding conventions and directory structures to support this.
* The idea is essentially "divide and conquer". We'll have a high-level view of the system, and then divide it into parts.
* An example violation would be forms code (which is a UI concern) that has business rules and database calls interspersed throughout. This increases what you have to understand in order to work with a part of the system. Likewise, you shouldn't need to change multiple areas of a program because a business rule changes. This is a cross-cutting concern.
* A first pass at creating separation of concerns is dividing a program into UI, DB, Business Rules and Graphics. But if you don't create communication rules between the concerns, then every concern will communicate with every other concern in every possible combination. We haven't decreased complexity because you still have to be aware of multiple areas of concern when working on one.
* Instead, you'll want to set up communication rules to enforce which concern can communicate with which other concerns. For example, the UI can call the Business Rules; the Business Rules can call the DB, etc. This reduces the dependencies between concerns.

## Complexity Management Summary

* It is helpful to understand what role each tool plays in reducing complexity, and use each approach as a heuristic.
* Understanding them also gives you different options for generating designs.
* Best way to come up with a good idea is to come up with many ideas.
* These different approaches give you different things to try.

# Naming

## Overview

This section of the course will talk about:
* Variable Names
* Routine Names

The general guideline is to create meaningful names. Naming is a significant part of programming, and naming applies to everything: variables, named constants, enumerated types, routines, classes, etc.

Naming is not only part of code comprehension, but also part of design quality, playing a role in abstraction, encapsulation and information hiding.

## Variable Names

Status variables

* Avoid names like "status", "flag" and other uninformative names that are more about the computer science implementation.
* Strive to create a name that represents the real-world entity, ie, `data_ready` or `character_type`.

Loop indexes

* Using a variable like `i` instead of `month` represents a missed documentation opportunity.
* Strive to enable others to just read the code instead of figuring out the code.
* For example, `i` to `52` could represent weeks or playing cards.

In general, names that are non-specific enough to be used for more than one purpose in a routine are bad names.

Simple, straight-forward and obvious is the goal.
* Make names as specific as possible.
* The more obvious, the better.
* Pushing names toward the real-world (and less technical or CS-like) is often a useful heuristic.

## Routine Names

* Naming is not always naming; sometimes it's design.
* Let real-world entities drive your naming.

Basic rules:
* Describe everything the routine does (if if doesn't, it could be a bad name or poor design--then split the routine into multiple routines).
* Make names of routines as long as necessary.
* Meaningless or vague verbs are warnings. Examples like `calc`, `handle_calc`, `perform_service`, or `handle_input` indicate the programmer needs to think deeper about the specific thing the routine does.
* Push names to a level of abstraction needed to hide implementation details.

## Routine Names: Example

For example, a name like `get_next_link` does not hide its implementation. A better name is `get_next_employee`. If the underlying implementation changes to an array, we don't need to change the name at all. This is why naming is so important. A better name can actually stop the ripple effect of a change and does a better job of information hiding.

* The abstraction is better.
* Hides a more important "secret" than the syntax of pointer operation.
* It's closer to the business problem than the computer science solution.
* A different name is actually a better design.

## Naming Conventions

* Goal is to establish patterns for common operations to avoid accidental complexity, such as getting an id.
  * `dependent.get_id()`
  * `supervisor()`
  * `employee.id.get()`
  * `candidate.id`
* This is an example of needless variability: when we do similar things in different ways, when they don't have to be.
* The same issue happens in abbreviations: put emphasis on read-time convenience.
* If you don't establish conventions, you'll use all possible conventions.

# Technical Debt

## Overview

Definition: A design or construction approach that is expedient in the short-term but that creates a technical context in which the same work will take longer or cost more to do later than it would cost to do now.

## The Business View vs. the Technical View

The Business view:

Reasons to take on technical debt:

* Shorten time to market
* Preserve startup capital
* In general: delay development expense

The Technical view:

Reasons to **not** take on technical debt:
* It creates a vicious circle:
  * it usually starts when we're behind schedule
  * we take on the debt
  * It reduces productivity
  * less time for new features
  * leading to being further behind schedule

* The business tends to be optimistic about the benefit of taking on the debt and the costs of carrying the debt.
* The technical staff feels the opposite.
* The truth is usually in the middle.
* The technical debt metaphor is a good starting point to have constructive discussions and the relative tradeoffs of the decision to take on debt.

Reasons to discuss technical debt:
* Helps to educate engineers about business decision-making.
* Helps to educate the business about technical decision-making.
* Raises awareness and transparency of an issue that is often ignored.
* Allows technical debt to be managed more explicitly.

## Short-Term vs. Long-Term Technical Debt

This is one of the main distinctions.

Short-term debt: We take on the debt with the expectation that we will pay off the debt in the short-term. This _may_ be okay if we in fact follow through. Examples include skipping unit tests to ship something or violating coding standards to get out a hotfix.

Long-term debt: Expectation is there is a strategic reason for taking on debt that will be paid off over the long-term. We should be getting a return from doing this that's higher than the cost to pay it off. It's difficult to find examples of long-term technical debt. Perhaps a decision that favors the current release instead of a second release years later.

## Intentional vs. Unintentional Technical Debt

Unintentional debt occurs despite our best efforts to write clean, quality code and designs. Examples include a junior developer writing bad code and not detecting it or a major design strategy turns out poorly. Another example is one company taking over another with technical debt, and now you own it. Another common one is a comprehensive refactoring that goes sideways and have to go backwards. 

**If you don't have a significant business reason for a large-scale refactoring, it is almost always best not to do it.**

Sometimes we take our best shot and it doesn't turn out as planned.

## Consider the debt's interest rate

* We want to look at the relationship between the cost to pay off the debt vs. the impact of paying it off. For example, if we have a high impact and low cost, we'll probably want to pay it off. If it's the opposite, where the impact is low and the cost high, we'll likely never pay off the debt. Then there's the area in the middle where we'll need to apply judgement.
* Pay off high-interest debt before low-interest debt.

## Categories of technical debt

* Unintentional Debt: Debt incurred unintentionally due to low quality work.
  * Honest mistakes
  * Careless mistakes

We should strive to never take on unintentional debt as much as it's possible to avoid it. There is no business benefit for it.

* Intentional debt: debt incurred on purpose.
  * Short-term: usually incurred reactively for tactical reasons.
    * Focused short-term debt: Individually identifiable shortcuts (like a car loan, ie, partial implementation of a class)
    * Unfocused short-term debt: Numerous tiny shortcuts (like credit card debt, ie, not following the coding standard)
  * Long-term: Usually incurred proactively for strategic reasons. We need to have a good business reason to take this on.

There are only two categories of "good" technical debt: Focused short-term debt and Long-term debt.

## Technical Debt Decision Making

* We're only talking about technical debt when we have at least two options. One that's the "clean" or purist option, and the other that's quick and dirty, and that has "interest payments."
* You should always consider a third option, one that's quick and dirty, but that also has no interest payments. This allows us some flexibility to pay off the debt since there's no high, ongoing interest payment.

## Tracking Technical Debt

* All good debt can be tracked and there are a variety of ways to do so, from logging it as a defect to putting it in the backlog.
* The key is that it must be tracked.

## Good and bad reasons to pay down debt

* Good reasons are normally based on business need or benefit. Find some way to explain in business terms why the debt should be paid down instead of technical reasons.
* Be wary of unfocused refactoring or re-architecting work, which tend to fail.
* Bad reasons are normally technical sounding. They are unlikely to be accepted by the business.
* Some debt reduction can be planned into the normal work flow, and is part of doing your job well, and shouldn't need justification. You don't need permission to do your job well. The business likely expects this.

## Approaches to paying down technical debt

* Do a debt reduction iteration immediately following a release (helps on short-term debt). If you have frequent releases, like daily, then just pick a point in time, such as once a week or once a month. We do not want to continually push it out.
* Individuals rotate through debt-reduction duty.
* Amortize small debt payments into each iteration. The business likely expects some ongoing effort to keeping the system in good shape and doesn't require permission. Above a certain threshold requires a discussion.

# Code-Level Optimization

## Reasons to be defensive about code-level optimization

What is it? It's "Semantic Preserving Transformations" of the program at the detailed coding level motivated by the desire to improve performance. In other words, we're not changing the inputs or outputs, but rather how the program transforms the input to the output.

It is not algorithm selection, but rather changes at the statement level intended to improve performance or reduce resource usage.

These optimizations must be made with a defensive-programming mindset because most optimizations don't actually achieve their purpose or actually decrease performance.

A very small part of most programs are responsible for most performance issues. Only 3% of code is responsible. **Make it right before making it fast--maybe.**

Reasons to be defensive with these optimizations:
* It has an adverse effect on complexity and code quality. The former which is our main imperative to reduce.
* Great example of adding accidental complexity. Not an attribute of the problem and entirely part of the solution.

## Defensive approach to code-level optimization

1. Write initial code emphasizing simplicity, readability, maintainability, modularity, etc.

If the performance is then not satisfactory (and most programs won't pass this test):

2. Measure performance hot-spots. We don't guess.
3. Perform semantic-preserving transformations _one at a time_.
4. Measure the impact of each transformation, and back out the 2/3 of transformations that don't work or don't work well enough.
5. Repeat until done in a targeted and disciplined way.

## McConnell's One Rule of Code Optimization

**You have to measure to know.**

First corollary: If you haven't measured, you don't know.
Second corollary: If you think you know, and you still haven't measured, you still don't know.

## Code Optimization is Counterintuitive

See examples in Chapter 26 of Code Complete.

## Conventional Wisdom is Wrong

## Do Good Coding Practices Adversely Affect Performance?

* This is conventional wisdom that is not true, and normally, false.
* It is not worth writing less clear code for the hopes of improving performance, unless you're willing to measure the affect.
* You cannot predict the effects of one style vs. another, such as using large number of small functions vs. a small number of large functions. Often the conventional wisdom is wrong for reasons you can predict. Always focus first on readability.

# Error Processing

## Error Processing Situations and Decisions

Situations calling for error processing:
* Input values that are out of range
* Input values of the wrong type
* Input values that are incomplete (missing one of the values we expect)
* Input values that are inconsistent with each other (ie, functions for triangles)
* Input values that are unusual
* Input values that are undefined
* Input values that are excessive (denial attacks)

Error processing decisions
* We must answer the following questions:
  * What does the program do with bad input values?
  * Do you need to handle every conceivable error, or just the common ones? It depends on the type of application you're building.
  * What parts of the program are responsible for doing the error processing?
  * What language mechanisms do you use to implement the error processing?
  * Should all errors be handled the same way?
  * Should all parts of the program handle errors the same way?
  * Are these coding decisions, design decisions or architectural decisions? There should be guidance; most common is lassez-faire.

## How much of the system's code exists to handle errors?

Role of Error Processing
* 25-75% of a typical system's code exists to implement the answers to the questions above.
* The key point is that a significant part of building a program is writing the error-handling code. This contributes much of the complexity that we introduce to our system.
 
## Error Processing Options

* Return a neutral value
* Substitute the next piece of valid data
* Return same answer as last time
* Use the closest legal value
* Log a warning message
* Return an error code
  * This is an architectural decision that error processing is not handled at a low level, instead error information is passed through calling hierarchies.
  * Don't just program "into" a language, make the decision and then program in a language.
* Call an error processing routine
  * Introduces coupling
* Print/display an error message
  * Implies errors are handled locally
  * Real systems shouldn't use these approach in all areas
* Shutdown
  * The best option is critical applications

## A Key Error-Processing Decision: Correctness vs. Robustness

* Correct: never returning an incorrect result, even if a result isn't returned at all. It is better to return no result than an inaccurate result.
* Robust: always returning a result, even if it is sometimes inaccurate.

Safety-critical applications favor correctness while consumer applications favor robustness. And some have a mixture of both.

The error processing options from the previous section are on a spectrum from more robust (ie, using a neutral value) to correct (ie, shutting down).

## The importance of error processing

* Error processing has system-wide construction implications (25%-75%).
* It also has system-wide performance implications (for robustness and correctness).
* Error processing is an architectural decision; you don't want to handle these decisions on a case-by-case basis. This is a major contributor to accidental complexity. We need to standardize the approaches to take instead of having needless variability.

# Assertions

## Overview

The assertions we're talking about here are those in the main program, not unit tests. They take the form:

```
assert condition, error text
```

and they are always expected to be true.

* Assertions document the design assumptions the routine or class is based on.
* Always consider using an assertion when you're thinking of documenting a design assumption in a comment. Assertions are better.
* Assertions document conditions that are true 100% of the time. This is different than error conditions, which we expect to crop up every now and then.
* If an assertion fails, the corrective action is to change the code.
* Conceptually, assertions are a development aid, they shouldn't be used in production software.
* They are normally compiled-in for development; compiled-out for production.

## The role of assertions

* Especially useful in Design by Contract.
* Design by Contract consists of:
  * Preconditions: Promises the calling routine makes to the called routine, ie, 0 will never be passed as an input; the list passed in is already sorted.
  * Postconditions: Promises the called routine makes to the calling routine, the things the calling routine can count on.
* Asserts are used to enforce these promises.
* Asserts are used for correctness, not robustness. Error handling tend towards robustness.

Situations that call for asserts:
* Large programs
* Complex programs
* Large team
* Geographically-distributed teams
* Long-lived codebases
* High-reliability requirements

* They are a defensive technique to prevent others from using your code incorrectly.

## Two Common Assertion Mistakes

1. Putting code that needs to be executed in production in an assertion. An assertion should never include side effects.
2. Confusing assertions with error processing. Assertions should be thought of as specialized comments, whereas error processing should be thought of as code. As yourself if you can replace the assertion or error with a comment to distinguish the two.

# Defect Detection Gap

## Minimize the gap between defect insertion and detection

* This is a key principle, and assertions have a role here.
* Defects are a function of the number of hours we work. What's not a constant is how quickly we remove them. On most projects, defect detection occurs after a significant lag after insertions, especially at the start of a project after a large amount of code has been written. This gap represents a hidden pool of latent defects that introduce uncertainty and issues. Then we have to fix them reactively and this often puts projects behind.
* On a well-run project, defect detection activities run closely behind detect insertion activities. This reduces uncertainty and issues that crop up down the line. Additionally, the costs of defects caught early are much smaller because they have less interaction effects.

Ways to reduce this lag:
* Assertions
* Unit tests, especially using TDD (this creates the smallest gap possible)
* Pair programming
* Single-stepping the code through a debugger

## The Principle Extends Beyond Coding

* Requirement inspections
* UI Prototyping
* Architecture inspections
* Architecture Proof of Concept
  * Spikes in general - these are highly recommended
* Putting the work in front of customers
* Frequent releases

## Single Stepping

* As soon as we finish writing code, we go into our debugger and watch the code execute line by line.
* Excellent to do with unit tests
* Form of self-review; be on the lookout for anything unanticipated.
* We should have expectations of how the code should execute in our minds and be on the lookout for anything that differs.

# High-Quality Routines

* If we ever catch ourselves choosing to gloss over code because it's too complicated, that's a big warning sign. We must step back and improve it.
* Document in code whenever possible.
* Use a boolean routine to create the smallest, useful routine for a particular purpose.
* Copy and paste is a design error. Anytime we find ourselves doing this is an opportunity to properly factor our code.

Valid reasons for creating a routine:
* Avoid duplication
* Reduce complexity
* Increase readability
* Hide sequences
* Hide pointer operations
* Improve portability
* Simplify complicated boolean tests
* Isolate complexity
* Hide implementation details
* Limit effects of changes to stop rippling effects of changes
* Hide global data
* Make central points of control
* Facilitate reusable code, especially forward-looking reuse (speculative requirements)
* Support debugging
* Entry point for testing (ie, to bypass the UI)
* Subbing out incomplete functionality

# Pseudocode Programming

## The Pseudocode programming process

1. Write each step of the process in English in comments (focus on the what and not the how)
2. Review the pseudocode and look for improvements
3. Fill in the code below each comment
  * You may need to apply the process recursively (needed because the "how" from step 1 expands to the "what")
4. keep the pseudocode as comments

## Advantages of this process

* Easier to code initially--particularly if you have coder's block
* Easier to review
* Results in better organized code
* Automatic comments
* Easier to resume work when interrupted
* Fewer errors because it forces you to think about the design before coding. There's less investment in what you've done so you're more likely to change the design if necessary.

# Anticipating Change

## Sources of Change

* One characteristic of great designers is their ability to anticipate change, and then do something about it, which is a separate point.

Sources:
* Hardware dependencies
* File formats
* Inputs and outputs
* Nonstandard language features
* Difficult design and implementation areas
* Global variables
* Implementation of specific data structures
* Business rules
* Sequences of which items will be processed
* Items just barely left out from the last release
* Features planned for the next version

Take a look at the handout of sources of change.

## General Techniques for Anticipating Change

* Use abstract interfaces
* Use named-constants for data structure changes
* Use late binding strategies
* Use table-driven techniques
* Use routines instead of duplicating code. Much easier to change something in one place.
* Use simple routines that perform simple, small functions.
* Keep unrelated operations separate
* Separate code for general functionality from specialized functionality

# Teamwork is Communication

## Who are you writing code for?

* Writing code for the computer is a given.
* Writing code that others can understand is the true mark of a professional programmer. This is the mindset to go after once you get beyond mastering the syntax of programming.

## Program layout as communication

* Layout your program to help the human reader.
* The visual layout of the code should reflect the logical layout of the code.

## Programming as a communication activity

* There are typically 10 generations of maintenance programmers that ultimately work on a piece of code.
* 50-60% of their time is spent just reading to understand what the code does.
* Thus, the principles of creating simple and readable code pays dividends for the life of a piece of code.
* Code reading is where we get the majority of our efficiency gains by writing good code.

## Effective vs. Ineffective Comments

Ineffective:
* Repeat of the code
* Explanation of the code
* Maintenance comments - ie, when a bug on a line was fixed; belongs in version control commit comment

Effective:
* Marker in the code - ie FIXME, TODO - only okay temporarily and if they are standardized so you can search for it
* Summary of the code
* Description of the code's intent
* Information that cannot be put in the code itself, ie links to references
* Overview or introduction to the code

# Debugging

## The Scientific Method of Debugging

Popular approach: Debugging by superstition
* Just guess what the error is
* Don't waste time trying to understand the problem
* Fix the error with the most obvious fix

Debugging by superstition is a terrible approach and is the reason for much bad code.

Contrast this with the scientific method of debugging:

1. Stabilize the error by making it reproducible.
2. Locate the source of the error, the actual root cause.
3. Fix the error at the root cause
4. Review the fix with your brains, and then test it with the computer
5. Learn from the error
  * Look for similar errors. Was the error copied elsewhere?
  * Do a root cause analysis: could you have used an assert or other programming technique to avoid the error and detect it sooner?

## Tips for finding defects

Most debugging is easy if we follow the scientific approach. However, sometimes that doesn't even surface the error. In that case, a checklist of tips is greatly helpful.

* Use all the data available to make your hypothesis. Your hypothesis must explain all the cases you're seeing.
* Refine the test cases that produce the error. Using an binary search with the inputs that do or don't produce the error.
* Try to reproduce the error in several different ways. Triangulate on the error.
* Use the results of negative tests, those that _don't_ produce the error. They provide big hints because they provide cases of when the code actually works.
* Narrow the suspicious part of the code. Again, using binary search is a good process.
* Expand the suspicious part of the code. Sometimes you are so confident that the error is in a certain area and the answer lies outside. We can sometimes get blinders.
* Be suspicious of routines that have had errors before. There are modules and routines that can account for the majority of errors (80/20 principle).
* Check code that recently changed. Use version control to narrow down the search space. Using continuous integration greatly helps support this.
* Check for common errors that you're prone to making.
* Talk to someone else about the problem.
* Take a break from the problem. Harness the power of your subconscious mind.
* Bring up the code in the debugger.
* Read any compiler or interpreter warnings. Turn warning levels up.
* If after a long time of searching, ask if it's a design error (mismatch or bad design) at a higher-level.
* Ask if it's a test data error. Make sure your test data matches what's in production and has the same assumptions.
* Avoid defects in the first place by writing good code, using defensive programming practices and strive for simplicity.

## Tips for Fixing Defects

* Understand the root cause and not the symptom of the problem before fixing it.
* Understand the surrounding program and context around the problem, and not just the problem itself. This will help prevent introducing another error.
* Confirm the error diagnosis. Your hypothesis needs to explain both when the error occurs and when it does not.
* Relax.
* Make sure you're able to get back to the last stable state of the code by committing often when fixing the defect.
* Make one change at a time to avoid destabilizing the code and introducing another error.
* Check your fix
* Run the tests
* Commit and run build
* Check for similar errors elsewhere

## Brute Force Debugging

* This is a debugging approach that you know will work but is time consuming.
* Make sure you set a time to do an adhoc debugging process before shifting to brute force debugging. Don't be stubborn and don't avoid brute force approaches. Be aware of doing debugging for too long before shifting to better approaches.
* Make a list of things to try.

## Examples of brute force debugging

* Throw away the section of code and redesign/rebuild it from scratch. You'll probably have lessons to use from debugging the original code.
* Compile with full debugging information.
* Set the warning levels at the most picky level.
* Break on every exception.
* Strap on a unit test harness. Can separate whether the problem is a single routine or an interaction with other parts of the code.
* Step through a loop 150 times to get the error.
* Instrument the code with print statements.
* Replicate the end user's full machine configuration.
* Perform a full design or code review to the problematic section of code.
* Integrate code in small pieces and test each to confirm it works. Back up if necessary.
