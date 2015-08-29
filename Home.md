Welcome to the javatraining wiki!

# Start a new Java project

1. Start IntelliJ and create a new project via _File --> New --> Project_

# Set up a Java build tool

* Add a Maven _pom.xml_ file ([Maven tutorial] (https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html))
* And/or add a _build.gradle_ file ([Gradle tutorial](https://docs.gradle.org/current/userguide/tutorial_java_projects.html))

1. Add the JUnit library as a test dependency
1. Set the source and target Java to be 1.7

# Problems to Solve

In order to learn the new code base and get to grips with the Java ecosystem you've been handed a bunch of support tickets to solve.

## A customer reports that when she compares a `widget2000` item with a `widget2001` item that the result is saying that they're equal.

1. Write a test case to prove this support ticket
1. Write a test case to test what the correct behaviour should be
1. Alter the implementation to fix the bug
1. Remove the test case that proved the bug
1. Refactor the implementation to be less verbose about its casting and to be more readable

## A customer has reported that they were able to Internal Discount Coupons into the cart!

1. Write a test case to prove this support ticket
1. Write a test case to test that the Cart is restricted to Items (can you?)
1. Alter the implementation to ensure that the cart can only hold items
1. Remove the test case that proved the bug
1. Refactor the implementation to be less verbose about its casting and to be more readable
1. Are any other methods impacted by this change?  Can you refactor them to be simpler?

## The order numbering system has hit 32_000_000_000 but the Shopping cart can't deal with that large a number, please fix!

1. Write a test to see if you can replicate this behaviour (can you?)
1. Allow for larger orderIDs

## Customers are complaining that sometimes they become a different Person in their cart?

1. Write a test to see if you can replicate this behaviour
1. Protect the cart!

## In the recent upgrade all customers complained they're getting the same order id of 250

1. Write a test to see if you can replicate this behaviour
1. Ensure that a sensible order generation technique is put in place (Random?, Incremental?)
1. Ensure that no 2 instances of the Cart can have the same order id...

## During a code review a business analyst picked up that `Person` should really be `User`.

1. Use IntelliJ to refactor this in one step.  Try to pick up String references etc as well in that refactor step

## The code is not well organised into packages.  Put domain objects into their own package, APIs into another and services in another.

## When looking at the Shopper screen you are unable to go back to the Cart!

1. Add a reference back to the Cart from the shopper

## Marketing wan the Shoppers to be called "Most valued guests" as their salutation.

1. Add a failing test to confirm this behaviour
1. Override the getSalutation method in Shopper

## Shoppers keep losing their carts, we need to write them to disk.

1. Implement the saveCartToDisk method in Shopping Cart using Files, Paths and making up your own CSV format.
1. Extra for experts - can you find a free OSS lib that does CSV writing?

# There are now 10 new engineers on the project.

1. Please Javadoc all the public classes and methods

# Extra fun

1. Bob claims that the code compiles on his machine, but it doesn't on yours. In the interests of neutrality your team lead asks you to set up a Jenkins CI server and add the project as a build.


