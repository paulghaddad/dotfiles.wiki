* [What is Design?](#what-is-design)
* [Measuring Design Complexity](#measuring-design-complexity)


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

* The amount of decisions we are nesting in a function. It is the amount of _dependent_ decisions that need to be made. This is worse than decisions that are made independently.


