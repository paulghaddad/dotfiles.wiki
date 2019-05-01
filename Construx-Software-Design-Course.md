* [What is Design?](#what-is-design)
* [Measuring Design Complexity](#measuring-design-complexity)
* [Fundamental Design Principles](#fundamental-design-principles)
* [Design Creativity](#design-creativity)
* [Data Structure Design](#data-structure-design)
* [Detailed Design](#detailed-design)
* [High Level Design](#high-level-design)
* [Architecture Level Design](#architecture-level-design)
* [Non-Functional Requirements](#conflicting-illities)

***


# What is Design?

## Design

* Design has many perspectives:
  * Activity (verb) view: What are we doing?
  * Product (noun) view: What is the result of having done the design?
  * Tool view: For managing complexity and short and long-term communication
* Design is one activity of what we do, along with requirements, construction and testing.
  * Requirements are decisions that someone else made, ie stakeholders.
  * Design is decisions developers make.
  * Think of design and construction are not different things altogether, rather they are two different views of the same thing. Design is a description of the software's internal structure that will serve as a basis for its construction.
  * Goals of design:
    * Identify the significant elements of the internal structure.
    * Explain the important relationships between those elements.
    * Provide sufficient detail to construct the elements.
* Good design should lead both to effective code as well as effectiveness in _building_ the code.

## Complexity

* Complexity is the number one thing we affect as developers that impacts the building and maintaining of a project. We do not want complexity to get out of hand.
* Complexity has essential and accidental properties:
  * Essential properties: The properties of a thing by virtue of being that thing, ie, the complexity built into Turbotax, which is driven by the US tax law. The is the complexity that's part of the **problem space**.
  * Accidental properties: The properties a thing happens to have. ie threading, scalability, etc.. This is the complexity that's part of the **solution space**.
    * Necessary: Adding complexity to meet certain requirements, such as scalability.
    * Unnecessary: Adding complexity because it's interesting. Resume driven development.
* The goal is to minimize accidental and necessary complexity, and get rid of as much of the necessary accidental complexity as possible, such as through refactoring.
* Design is essentially a complexity management tool.

## Design is a communication tool

* Analyze proposed designs.
* Evaluate tradeoffs
* Use as the basis for construction
* A resource for all testing
* Code cannot be self-documenting because it only tells you what it _does_, not _what_ it was **intended** to do. It also answers the question of why does the code look the way it does. "Has to be" vs "happens to be". These answers are pertinent for long-term maintenance, we want to know the **why**.

# Measuring Design Complexity

* To measure complexity, we must be able to measure it.
* There are four measures we will consider:
  * Cyclomatric complexity
  * Depth of decision making
  * Number of parameters
  * Fan out

## Cyclomatric complexity

* The number of pathways or decisions through a section of code.
* COrrelation of complexity to defects is strongest at the function level, not at the class or package level. At the package level and above, it is no better than using lines of code to correlate with defect rate.

## Depth of Decision Nesting

* The amount of decisions we are nesting in a function. It is the amount of _dependent_ decisions that need to be made. This is worse than decisions that are made independently. We want to limit the depth of decision making.

## Restrict the number of parameters

* Do not allow a function's interface to have more than 4 parameters.

## Fan Out

* Measures the numbers of unique child functions are called by a function.
* You want to limit the degree of fan out.

## Local vs. Global Complexity

* Understand the difference between local and global complexity. High local complexity is illustrated by a program consisting of a single function; it's cyclomatic complexity would be extremely high and the complexity of the local function very high. Designs with high cyclomatic complexity and depth of decision making are too locally complex.
* Global complexity is illustrated by 50,000 one line methods. Fan out would be extremely high and the global complexity is very high. A high number of parameters also indicates high global complexity.
* We can trade local complexity for global complexity. We want to have a good balance of local and global complexity; we want to _minimize_ the total complexity of the codebase, which is local complexity + global complexity.
* Strive for the minimum of total complexity and be willing to trade local and global complexity for one another (ie by extracting a method or inlining code instead of calling an inline method). And it's also possible to reduce local and global complexity at the same time in some circumstances.

# Fundamental Design Principles

## Syntax vs. Semantics

* Syntax is about structure; semantics is about meaning.
* The last section was all about syntax; this section is all about semantics. We're going to look at _what the code means_. Bugs or defects are all about semantic inconsistency: what the code should do vs what it's actually doing.

## Principle: Use Abstraction

* The principal of ignoring those aspects of a subject that are not relevant to the current purpose in order to concentrate solely on those that are. It is permission to ignore.
* It's our best tool against complexity.
* Abstraction at the cost of performance has always been a point of discussion. Better hardware performance has nullified the performance arguments and allowed us to move up in levels of abstraction.
* A great illustration of abstraction is what lies beneath `print`. There are many lines of code to perform this function, but we do not care about it when using `print`.
* A great test of abstraction is taking four pictures and identifying the abstractions to isolate one of the items from the rest.
* **Those who are good at abstracting write the smallest, cleanest code that covers the problem space; they are the best coders.**

## Principle: Encapsulate Design Decisions

* Abstraction and encapsulation are related, but different.
* Abstraction is permission to ignore. Encapsulation takes this one step further and hides the details from you altogether. Encapsulating design decisions means you are hiding those decisions; modules should be "black boxes."
* External access to a module is restricted to an interface. You should program _to_ an interface, hot _through_ an interface.
* Large programs that use encapsulation effectively are much easier to change, by a factor of 4, than those that don't.
* It is the basis of structured and object-oriented design.

## Design by Contract

* Functions need to be understood-and specified-in terms of a contract:
  * What it requires beforehand.
  * What it guarantees afterwards.
* In addition to the syntactics of calling a function, the semantics must match the interface of the function. This is the cause of many defects: a semantic mismatch. The interface should define what it requires and guarantees both syntactically and semantically.
* The elements of a contact:
  * requires:
    * Constraints on input parameters
    * Constraints on state
  * guarantees:
    * Constraints on output parameters (including meaning): ie, returns True only when successful, otherwise...
    * Constraints on state: log file is no longer open for write
    * Errors/exceptions
    * Possibly performance limitations
  * Do not include elements already enforced by the language.

```
Example:

def is_language_installed(lang_code):
  # purpose
  #  tells whether or not a given language package is present on a device
  # requires
  #  lang_code is a valid language code
  # guarantees
  #  returns True only when language package lang_code is present
```

  * Without design by contract, there can be no encapsulation because the caller will have to read the underlying code of the interface function. What this can lead to is a developer writing code based on the underlying implementation, and then that implementation changes. Encapsulation is broken; violations of encapsulation often cause defects.
  * All semantic decisions need to be communicated by the programmer implementing the interface. With the syntactic description of the interface, along with the contract providing semantic decisions, a caller does not need to see anything else in the code.

## Principle: Maximize Cohesion; Minimize Coupling

* To solve a problem, we first decompose a problem into smaller elements, and then use recomposition to use these smaller elements together.
* Cohesion and coupling help you assess different decompositions and choose among them.
* Cohesion: Indivisibility of a given part. We want all elements of a decomposition to solve exactly one problem, not multiple problems.

```
Example: The above code is violating cohesion because it's doing two things. querying for a language as well as deleting a language

def is_language_installed(lang_code, keep):
  # purpose
  #  tells whether or not a given language package is present on a device
  # requires
  #  lang_code is a valid language code
  # guarantees
  #   When keep is true:
  #     returns True only when language package lang_code is present; otherwise returns false
  #   When keep is false:
  #     then deletes the language package for lang_code and returns false
```

* Coupling Flavor 1: Do not connect things that shouldn't be connected. We do not want unnecessary connections.
  * This is manifested in the Law of Demeter, the Principle of Least Knowledge
    * Method `M` of Object `O` may only invoke methods of:
      * `O` itself
      * `O`'s direct component objects (its member objects)
      * `M`'s parameters (parameters it became aware of by being passed them)
      * Objects created/instantiated within `M`
    * Otherwise, do not talk talk to the objects.
    * Avoid invoking methods of objects returned by other methods:
      * `a.b().c()` breaks law; `a.b()` does not
    * Breaking this law creates coupling between objects that shouldn't be connected.
* Coupling Flavor 2: If things need to be connected, make the connection as loose as possible.
  * Example: A tv accepting different connections by way of HDMI or RGA cords instead of solder connections.

* We want to examine the cohesion and coupling of the software together:
  * What is the decomposition represented by the software?
  * Is it highly cohesive, or can the cohesion be improved?
  * Is it loosely coupled, or can the coupling be improved?

* Remember that some coupling must exist in a system--things must be connected--to do any work. The key distinction is whether there's loose or tight coupling.
* Coupling and cohesion apply at the method level--methods should be highly cohesive and loosely coupled.
* The same thing applies at the class level. The methods of a class should be highly cohesive and classes should be loosely coupled with each other.
* Indeed, this applies at all levels of a system: individual lines of code -> methods/functions -> classes -> packages -> system. Cohesion and coupling are pervasive properties that should apply at all levels of the decomposition.
* **Cohesion measures single-purposeness; coupling measures independence.**

## Principle: Design to Invariants

* Product Families: A good example is cars. Although the F-150 and Expedition look like different cars serving different consumers with different value propositions, they are actually the same car to Ford. The are built at the same plant off the same platform.
* Designing to invariants:
  1. First, from a requirements perspective, perform a commonality analysis. What are the requirements that are in common across all possible _instances_ of the product family? This list is the invariant requirements.
  2. Second, from a requirements perspective, perform a variability analysis. In what ways are the possible instances of the product family different?
* Designing to invariants helps provide you with your software platform.

## Principle: Design for Change

* Used in conjunction with Design to Invariants.
* Separate common functionality from variable functionality. 
* Strategies:
  * Conditional compilation: something like `ifdef` blocks in C.
  * Inheritance: The base class contains the common functionality and the subclasses contain variant functionality. 
  * Architectural layering: ie, A transport layer in the client code to hide communication protocol variability through an abstract interface.
  * Design patterns: Hide variability behind an abstract interface with the adapter, bridge, strategy, factory method, abstract factory, template method, iterator, decoratory, proxy, etc, patterns.
  * Multiple approaches exist to delay binding variant value(s):
    * Named constants instead of magic numbers
    * Configuration/preference registry files
    * Dependency injection
    * Inversion of control
    * Data-driven design
    * Self-configuration
* An excellent example is Turbotax. There is the federal taxes in the US and CA; the states and provinces have a variety of variances and commonalities. This is an example of data-driven design.
* One of the challenges is that requirements change. Understand the analogy of half-lives. Some requirements have long half-lives, ie billions of years, and others have half-lives measured in hours. Requirements that will remain relevant as long as the product's lifecycle are invariants: make those part of the product platform. OThers will change multiple times during the product's lifecycle: design for change. 
* When designing to invariants and for change, consider these economic questions:
  1. How much does it cost now to build the simplest possible thing that could work (the Agile approach)?
  2. How much will it cost later to make the product do more than the simplest possible thing?
  3. HOw much does it cost now to build something that's expandable in the future?
* You must consider the benefit/cost tradeoffs of these questions.
* Stable designs are built on invariants.

## Principal: Avoid Premature Optimization

* Make sure we're getting the right answer first (the code works correctly with a simple approach) before worrying about getting the right answer quickly.
* Strategy:
  * Develop an initial design and code emphasizing simplicity, readability, maintainability, modularity, etc. Get rid of all accidental complexity.
  * If and only if performance is not satisfactory, then repeat above until it is.
  * If and only if performance is not satisfactory: 
    * _Measure_ to find the performance bottlenecks; don't just guess.
    * Identify a candidate optimization: Revise data structures and algorithms in critical modules; use semantics preserving transformations; work at a lower level, ie tune the OS and environment, use higher-performance technology, hand-assemble critical code, etc.
    * Measure the result of the change you made:  Undo the 2/3 that didn't help or didn't help enough; solidify the 1/3 that did help enough; document what/why/how. Make sure the return on the optimization is worth the change.

## Principal: Fisher's Fundamental Theorem

* The rate of increase in fitness of any organism at any time is equal to its genetic variance in fitness at that time.
* The more highly adapted an organism is to a specific environment, the better it can survive and perform in that environment but the worse it can survive and perform in others.
* Performance and portability is a fundamental tradeoff.

# Design Creativity

## Solving the right problem

* Solve the problem that needs to be solved, not necessarily the problem you were told to solve.
* Sometimes requirements are solutions in disguise, not requirements to solve but a solution to implement.
* Use Toyoda's Five Whys technique if you've been given a solution to implement:
  * Ask "why is this a requirements?" If the reason is not "Otherwise the business won't work", analyze the reason to get closer to the real problem until you ask the question and the answer is, Otherwise the business won't work".
  * We want a solution at the ideal balance of effectiveness and cost to implement. Solve the problem that needs to be solved.

## Attributes of great designers

* Nestor's seven attributes:
  * A large set of standard patterns (paradigms)
  * Lived through failure and learned from it
  * Mastery of tools
  * No fear of essential complexity in the problem space
  * A strong preference for simplicity and reduction of accidental complexity in the solution space
  * An innate ability to anticipate change
  * An appreciation for the user's perspective

## Satisficing: A common design technique

* Based on establishing an acceptable range of values for different criteria related to the decision.
* Any alternative with one or more attributes outside this range is discarded.
* The process stops when the first acceptable solution is proposed, not necessarily the best one. This is appropriate when satisfactory performance, rather than optimal performance, is sufficient.
* When optimal performance is necessary, always identify several valid alternatives because satisficing will not guarantee an optimal solution.
* A decision that considers several alternatives is almost certain to yield a more optimal choice than one that stops at the first acceptable one.

## The Design Process

1. Build a mental model of the proposed solution.
2. Mentally subject the model to a set of test scenarios to see if it behaves correctly.
  * If incorrect, revise to correct deficiencies
  * If correct, subject to more test scenarios
3. When a sufficient set of test scenarios have been passed, the model is assumed to be suitable. You can translate it to an external representation (paper, whiteboard, etc).

The process is:
* entirely cognitive
* Is iterative
* Is at risk of satisficing
* Requires creativity

## Defining and pursuing creativity

* Creativity is a solution that's useful, novel and non-obvious.
* "It requires me to reject or modify previously-held beliefs.
* Fudd's first law of creativity: To come up with a good idea, come up with as many ideas as you can and then throw out the bad ones.
* McBreen's Rule of Three:
  * If it's an important design decision, always have at least three viable designs.
  * This forces consideration of different choices, forces more careful evaluation of choices, and illuminates the design criteria you should use.
  * Make sure there's always three solutions. If one is eliminated, another needs to be created.

## Creativity Techniques

* Assumption busting: list and then try to bust assumptions.
* Brainstorming
* SCAMMPERR
* Brainsketching
* Brutethink
* Forcefit Game
* Problem Reversal: IF I can't solve problem X, can I solve problem NOT X.
* Three Strikes

## Resources:

* Edward de Bono
* Roger von Oech

## Design Criteria

Possible criteria include: 
* Complexity
* Execution speed
* Memory usage
* Reusability/Portability
* Synchronization/Multithread/Multitask
* Scalability
* Clarity
* Testability

# Data Structure Design

## Importance of Data Structure Design

Data dominates. If you choose the right data structures, the algorithms will be almost self-evident. Data structures, not algorithms, are central to programming.

If you choose the right data structures, the algorithms will be easy to implement; if you don't they will be hard. Thus, write stupid code that uses smart data.

## Data Structure Design Paradigms

There are three paradigms:
* Hierarchical
* Network
* Relational

### Hierarchical

Data is structured in the form of a tree:

* One parent entry point: the root
* The root is followed by a set of subordinate records, each of which can be the parent of further subordinates.
* Subordinate records have exactly one parent. Only the root has no parent.
* The records are linked by pointers.

Advantages:
* Fairly simple and intuitive
* Proven in practice
* Good and predictable performance

Disadvantages:
* Child to parent accesses are clumsy
* Inserting and deleting records can be tricky
* Inherently rigid data structure can reduce maintainability

### Network

* Similar to hierarchical, but with a relaxed constraint: any record can have more than one parent

Advantages:
* Generally more applicable than hierarchical
* Proven in practice
* Good performance but slightly less predicable

Disadvantages:
* More complex than hierarchical
* Child to parent accesses are still clumsy
* Inserting and deleting records still tricky
* Inherently rigid data structure can reduce maintainability

* Note: object-oriented programming is a network structure internally

### Relational

* Data is represented by a collection of relations (tables)
* Each relation contains a set of identically-structured records (rows)
* The records contain one or more attributes (columns)
* Record-to-record links are visible data values, not hidden pointers

Advantages:
* Simplicity
* Navigation in all directions is equally easy
* Strong theoretical foundation and proven in practice

Disadvantages:
* Difficult without an RDBMS engine; very complex under the hood
* Generally slower performance

## Normalization

Cohesion and Coupling for Data Structures
* Fields should be highly cohesive about entities they describe
* Entities should be loosely coupled with other entities

### Domain Key Normal Form

[Domain Key Normal Form screenshot]

If you express all of your business constraints on the information entirely in the form of domain and key constraints, your data model is DK/NF and will be free of insertion and deletion anomalies:

* Insertion anomaly: Adding an instance can violate a constraint.
* Deletion anomaly: Deleting an instance can lose information or violate a constraint.

If you work exclusively in DK/NF, not only will you be in compliance with this normalization, but also in _all_ normalizations from first to fifth and above.

### Access Path Mapping

Start with identifying the access paths between your entities, such as a customer places an order. Once done, this will give you hints about the relationships and pointer structures between them, but also which paradigm is best.

## Denomalization

* Denomalization is the approach, and optimization is the goal.
* If you start in the relational model, you can push it in many directions; they same is not true of the other models. Start with the most general form and push it in the direction you need.
* You first must identify opportunities for optimization: you can use a usage matrix as an analytical way to identify optimization leverage, instead of building it and identifying through use and empirical analysis the bottlenecks.

[insert usage matrix description]
[insert usage matrix example]

## Data Structure Optimization Techniques

Four methods:
* Horizontal split
* Vertical split
* Horizontal merge
* Vertical merge

Each can improve performance but at the cost of reducing cohesion, increasing coupling, adding accidental complexity and reducing portability.

[insert horizontal split 1]
[insert horizontal split 2]
[insert horizontal split 3

[insert vertical split 1]
[insert vertical split 2]

[insert vertical merge 1]
[insert vertical merge 2]

[insert horizontal merge 1]
[insert horizontal merge 2]

# Detailed Design

We are shifting our focus from Data Structure paradigms to functional paradigms:

1. Detailed design: The design inside a function.
2. High-level design: Design in which there's a one-to-one correspondence between things on the design diagram and units of source code in a source control management system.
3. Architectural design: One item in the design diagram stands for many units of source code.

Detailed design is a description of the internal structure and behavior of a high-level design element. The description is sufficiently detailed to support both the construction and maintenance of the element.

## The Refactoring Process

Restructuring the design and code in a disciplined way to improve the structure without changing its behavior (semantics). Make these improvements slowly over time, and use an iterative approach.

1. Find code that warrants refactoring: it smells: check out the code smells from _Refactoring_.
2. If that code doesn't have tests, introduce them. Make sure the code worked before the refactoring and that it still works afterwards.
3. Choose the refactoring
4. Apply the refactoring
5. Test that the refactored code behaves properly

When to analyze refactorings: to better understand a refactorings value, make sure to examine it both syntactically and semantically:
* What did this refactoring do to cyclomatic complexity, decision nesting, number of parameters and fan out?
* What did this refactoring do to cohesion, coupling, abstraction, design to invariants, and change for design?

Advantages of refactoring:
* It's a systematic process for improving the quality of the code base, which extends product lifetime and development speed.
* It's a developer learning experience.
* Low-risk if done with a test-first approach.

Disadvantages:
* Refactoring wrong code still gives you wrong code.
* Higher risk without test-first.
* Maybe you really need a high-level or architectural refactoring instead of a local one.

## Semantics-Preserving Transformations

In contrast to refactoring:
* Refactoring: We're examining code that is accidentally (unnecessarily) too complex and we're decreasing that complexity.
* Semantics-Preserving Transformations: We're starting with code that is correct and gets the job done, and we're transforming it (while preserving its semantics) so that it uses less of a critical resource.

[insert semantics preserving samples]

[insert semantics preserving process text]

Advantages:
* It's a systematic process for improving performance.

Disadvantages:
* It increases complexity and decreases maintainability
* Optimizing wrong code still gives you wrong code. Make sure it's correct before you optimize.
* The optimized code is probably less portable.

Be very careful before optimizing, this is the importance of avoiding premature optimization. We want to write the simplest code possible to give our interpreter/compiler the chance to optimize for us. We also want to be deliberate about measuring performance, identifying bottlenecks, applying optimizations and then re-measuring to ensure we're getting the value from the optimization that we think we're getting.

## Error Handling

Principle: What you do about an error you recognize should be proportional to what's the worst thing that could happen if you do nothing.

Situations calling for error handling:
* Invalid input parameters to a function
* Inappropriate initial state
* Resource not available
* Security violation
* Mathematical overflow/underflow
* and many more

### Error handling decisions

[insert error handling decisions text]

### Correctness vs. Robustness

[insert correctness robustness text]

Think of correctness and robustness on a spectrum

[insert correctness robustness spectrum text]

## Dimensions of Error Handling

There are three dimensions:
* Error processing: What to do, if anything?
* Error notification: Who to tell, if anyone?
* Continue or stop: Accept and move on, or quit? If quitting, what's the scope of the quit?

Error processing strategies, from correct to robust:
* Prevent the error in the first place: Use strong typing
* Buy information: pre-query
* Restore: do a rollback
* Recover: Contain damage; alternative; reserve

Error notification strategies:

[insert error notification strategies]

Error notification principles:

[insert error notification principles]

On error handling: The much bigger problem in software reliability is not how we communicate errors, it's the state we are in after the error happens. "Now what" is more important than just notifying that something went wrong.

## The Importance of Error Handling

[insert importance of error handling]

# High Level Design

High level design is a description of the primary design elements and the significant relationships between them:
* One to one correspondence with identifiable source code modules
* Typically focuses on existence, role and interface

This design should encapsulate design details so a consumer can use another's code without having to read it.

## Paradigm: Structured Design

Structured design preceded and was replaced by the OO paradigm, but there's a lot of existing legacy code that uses it.

[insert structured design]

Advantages:
* Generally a well known approach
* The structured chart diagram helps improve design quality
* Compatible with most legacy code

Disadvantages:
* Doesn't scale well to large applications
* The focus on function typically ignores data complexity

## Data Flow is not the same as Control Flow

Data flow is all about where information is created and where information is consumed, and unfortunately most programmers are taught control flow without a concern for data flow. Data flow is determined by the business. and we have to overlay the data flow on top of the control flow.

[insert data flow is not control flow text]

We first must understand the data flow, and must first get the information from the source to the destination. Notice the push/pull of data in the chart below. Our control flow needs to work with this.

[insert data flow example]

We are given the data flow, but choose the control flow. So we must first strive to understand the data flow needs, and then overlay the control flow to implement it. It is much harder to implement control flow, be wrong about the push/pull direction, and then adjust it later.

## Paradigm: Object-Oriented Design

[insert class diagram]

[insert sequence diagram]

### Principle: Liskov Substitutability

If T is a superclass of S, then objects of class T in the program must be replaceable with objects of class S without altering any desirable properties of the program--ie, its correctness.

Subclasses should be substitutable for one another. It is safe for a subclass to require less or the same for a method that is also implemented in the parent; it is not safe to require more than the superclass method. And for the guarantees, the subclass method must guarantee more or the same as the superclass method, but not less.

[insert liskov 1]

[insert liskov text]

A subclass must require no more and promise no less than its superclass.

Most literature presents Liskov Substitutability in the context of an inheritance hierarchy: superclass and subclass. But it applies to semantic substitutability in general. As long as the replacement requires no more and guarantees no less, it is semantically compatible. It applies to functions substitutability, even an API.

Accidental polymorphism is when a replacement has the same syntax but different semantics and leads to trouble. Liskov is about semantics.

### Principle: Favor Association over Inheritance

* Inheritance reuses behavior across the static hierarchy, so you can't change behavior at run time.
* Inheritance can break encapsulation because the subclass is very tightly coupled to the superclass.

[insert favor association]

### Advantages and Disadvantages of the Object-Oriented Paradigm

[insert oo advantages]

## Paradigm: Design Patterns

A design pattern is standard solution to a recurring problem within a particular context.

[insert design patterns text 1]

Patterns are prevalent in many professions, such as civil engineering, such as bridges.

[insert bridge forces]

Bridge designers consider these forces when designing a bridge and then choose a standard bridge that works best for them. They don't create a solution based on what's trendy.

[insert pattern forces 1]

[insert pattern forces 2]

### Advantages and Disadvantages of the Design Pattern Paradigm

[insert design patterns summary]

## Paradigm: Aspect-Oriented Design

[insert aspect 1]
[insert aspect 2]
[insert aspect 3]

## Paradigm: Agent-Oriented Design

Agent-oriented design combines object-orientation (where most objects are reactive) with AI or an inference engine  to make a proactive engine.

[insert agent 1]

## Paradigm: Jackson System Development

Most popular in the 80s and 90s and not as relevant now.

[insert jackson 1]

You write code that looks like the diagram.

[insert jackson 2]

[insert jackson 3]

[insert jackson 4]

# Architecture Level Design

These architectural styles are not mutually exclusive. You can embed styles within other styles.

[insert arch level of design]

At this level, we see emergent properties of the system that you can't see at lower levels.

[insert overview]

## Architecture Level Design Style: Pipes and Filters

[insert pipes 1]

This is the fundamental style of Unix.

Example: Each filter is primitive, but by piping them they achieve complex work. 

[insert pipes 2]

[insert pipes 3]

Advantages:

[insert pipes 4]

Disadvantages:

[insert pipes 5]

## Architecture Level Design Style: Event Distributor

An event recognizer dispatches events to specific handlers that respond appropriately to those kinds of events.

[insert event distributor 1]

An example is operating systems for computers and phones.

[insert event distributor 2]

## Architecture Level Design Style: Implicit Invocation

Commonly known as Pub-Sub.

[insert implicit invocation 1]

[insert implicit invocation 2]

[insert implicit invocation 3]

[insert implicit invocation 4]

## Architecture Level Design Style: Interpreter

[insert interpreter 1]

[insert interpreter 2]

[insert interpreter 3]

## Architecture Level Design Style: Plug-In

[insert plug-in 1]

[insert plug-in 2]

## Architecture Level Design Style: Blackboard

[insert blackboard 1]

A real-world example is airline scheduling systems.

[insert blackboard 2]

[insert blackboard 3]

## Architecture Level Design Style: Backplane

[insert backplane 1]

[insert backplane 2]

## Architecture Level Design Style: Model-View-Controller

[Insert MVC 1]

[Insert MVC 2]

[Insert MVC 3]

[Insert MVC 4]

Note that the same model can be used for different view/controller combinations.

## Architecture Level Design Style: Service-Oriented Architecture

[insert soa 1]

[insert soa 2]

### SOA Principles

[insert soa-principles]

[insert soa 3]

[insert soa 4]

## Architecture Level Design Style: Representational State Transfer

[insert rest 1]

### Principles:

[insert rest 2]

### Examples

Note the difference between "chunky" and "chatty" requests. The former puts more data in each request, such as posting all the students' grades, while the latter does puts on each individual student.

## Architecture Level Design Style: Layered System

## Architecture Level Design Style: Recursive Design

## How to Choose an Architectural Design

# Non-Functional Requirements

## ISO/IEC 25010 Software Production Quality Model

[insert iso 1]

[insert iso 2]

## Other "-ilities" not in ISO/IEC 25010

[insert other 1]

[insert other 2]

[insert other 3]

## Non-Functional "How Well" Requirements

For any requirement, there is a broader issue:

## Conflicting "illities"



