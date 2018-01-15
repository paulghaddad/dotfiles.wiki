# Explaining Variable

In this exercise, you'll be extracting explaining variables within the total method of Tipper.

An explaining variable is a variable whose name describes the purpose of the expression you're assigning to it. It's used to help break down longer, more complex expressions, making the final expression more manageable and easier to understand.

Read more about explaining variables.

## Exercise instructions

Extract a few new variables whose names explain their purpose.

Make sure the tests are passing by running:

```
rake
```

# Replace Variable with Query

Within the total method of the Tipper class, you'll be replacing variables with query methods.

While extracting variables can make longer expressions cleaner, it occasionally leads to longer methods as well. Turning these variables into methods not only simplifies your code, but encourages reuse of these new methods.

## Exercise instructions
Redefine your variables as query methods.

Make sure the tests are still passing by running:

```
rake
```

# Extract Method

If there's a group of expressions (or even a single expression) whose intention can be better described with a single, concise name, it's a sign that it can be extracted as a method.

In this exercise, you'll find several opportunities to do exactly that.

## Exercise instructions

Within the print method of the ReceiptPrinter class, extract some code out as methods.

Remember to:

Give each method a name that best describes its role within print;
Run the tests via rake to make sure they're all still passing.

# Extract Class

In this exercise, you'll be breaking up a class called SurveyInviter. This class contains two responsibilities: logic for sending invitations to each recipient, and logic for parsing a list of email addresses. Let's split the class into two in order to separate these responsibilities.

# Exercise instructions

Extract a new class from SurveyInviter (located at lib/survey_inviter.rb) to split the recipients string into multiple email addresses. Make sure to write tests for the new class as you go.

Use the new class from SurveyInviter.

Make sure all tests are passing by running:

```
rake
```

# Null Object: Part One

In this exercise, you'll create a class following the Null Object pattern in order to encapsulate conditional logic.

## Exercise instructions

* Open lib/user.rb in your favorite editor.
* Look for conditionals related to nil.
* Introduce a Null Object. Think of a good name based on what nil represents in this context.
* Replace a single conditional by moving the nil logic to the Null Object.
* Repeat step four until the nil cases are fully encapsulated within the Null Object.
* Make sure all tests pass by running rake.

# Null Object: Part Two

In this exercise, you'll use the Null Object pattern to encapsulate conditional logic relating to nil. The conditions in this exercise are more complex than the ones in the first exercise. You may want to use more than one Null Object class.

## Exercise instructions

* Open lib/user.rb in your favorite editor.
* Look for conditionals related to nil.
* Introduce a Null Object. Think of a good name based on what nil represents in this context.
* Replace a single conditional by moving the nil logic to the Null Object.
* Repeat step four until nothing else can be moved to the Null Object.
* Repeat steps three through five until the nil logic is entirely encapsulated within Null Objects.
* Make sure all tests pass by running rake.

# Extract Value Object

In this exercise, you'll be breaking out a value object from the ReportCard class.

Value Objects are objects that represent a value (such as a phone number or email address) rather than a unique, identifiable entity (such as a particular user in the system).

Value Objects are defined in terms of their contents, and are therefore immutable. Objects are things that have an identity, and may have different values over time. A User object, for example, might change its username attribute and still be the same object. An Address value object, on the other hand, cannot change. Changing the attributes of an Address instance make it a different object entirely.

Value Objects often implement information derived from a primitive object, such as the dollars and cents from a float, or the user name and domain from an email string.

## Exercise instructions

Extract a new grade value object from ReportCard (located at lib/report_card.rb). Make sure to add additional tests for the new object as you go.

Make sure all tests are passing by running:

```
rake
```

# Introduce Parameter Object

In this exercise, you'll be replacing a long list of parameters with a parameter object. The method in question is #calculate_cost in ShippingCalculator which currently takes up to five parameters. This abstraction pattern leads to cleaner code and helps to naturally group parameters.

## Exercise instructions

Replace the list of parameters in ShippingCalculator#calculate_cost with a singular parameter object. The existing test suite will need to be modified to accept one parameter as well, however, no new tests should need to be added as this is the "refactoring" phase of TDD.

When you're finished, ShippingCalculator#calculate_cost should accept just one parameter.

Make sure all tests are passing by running:

```
rake
```

# Extract Validator

In this exercise, you'll be breaking out a validator for phone numbers in the Person class. Currently the validator is a lengthy regular expression (credit: stack overflow) that matches the North American Numbering Plan (NANP) standards and includes the ability to use extensions.

Don't let the complexity of the regex intimidate you; it works as any other regex would in a validation and
trying to understand how it works is a great exercise in and of itself.

## Exercise instructions

Extract a new phone number validator from Person (located at lib/person.rb). Make sure to write tests for the new validator as you go.

In the end your code should be able to be called in-line as name_of_validator: true.

Make sure all tests are passing by running:

```
rake
```

# Cleaning up a Controller

In this exercise, you'll be cleaning up controller called ExpensesController. This controller has a number of responsibilities:

* List out existing expenses for a user
* Filter expenses by amount and approval status
* Create a new expense
* Email an admin after expenses are created
* Change name or amount unapproved expenses
* Mark expenses as deleted

That's quite a bit! Time to slim things down.

## Exercise instructions

Before you get started, make sure you run ./bin/setup to install gems
and set up your database.

You're going to want to do a few things to the existing controller code:

* All public methods should be as RESTful as possible
* Make sure the only logic that lives in your controller is related to handling your requests and responses
* Apply other techniques from previous exercises and tutorials to clean up this controller as much as possible

Make sure to write tests for any new classes you create during this exercise.

Also, make sure all tests pass before submitting by running rake.

# Replace Conditional with Polymorphism

Polymorphism allows us to have a single interface to handle entities of different types. In other words, we can send the same exact message to different objects and get different results in return.

In this exercise, you'll see that there's a method in the PhonePlan class that calculates the cost of a plan differently depending on its type. However, the class should only know how to retrieve the cost, not the details of how to calculate it. Let's extract some new classes to separate the concerns and hide those details.

## Exercise instructions

Open up lib/phone_plan.rb. There you will see a single method named cost. Its corresponding tests are in spec/lib/phone_plan_spec.rb.

Replace the conditionals in cost with polymorphism. Each conditional should be represented by a new class, accompanied by their own tests.

When you're done, make sure that all the tests are passing by running:

```
rake
```
