Imperative style—that what Java has provided us since its inception. In this
style, we tell Java every step of what we want it to do and then we watch it
faithfully exercise those steps. Thatts worked fine, but itts a bit low level.

declaratively—what we want rather than delve into how to do it.

class link :- 

imperative way to find if Chicago is in a collection of given cities—

      for(String city : cities) {
           if(city.equals("Chicago")) {
           found = true;
           break; 
           } 
          }
       System.out.println("Found chicago?:" + found);

This imperative version is noisy and low level; it has several moving parts.
We first initialize a smelly boolean flag named found and then walk through each
element in the collection. If we found the city weere looking for, then we set
the flag and break out of the loop.

       System.out.println("Found chicago?:" + cities.contains("Chicago"));
That's one example of declarative style—the contains() method helped us get
directly to our business.

### Tangible Improvements
That change improved our code in quite a few ways:
* • No messing around with mutable variables
* • Iteration steps wrapped under the hood
* • Less clutter
* • Better clarity; retains our focus
* • Less impedance; code closely trails the business intent
* • Less error prone
* • Easier to understand and maintain

Let's look at another example. We'll define a collection of prices and try out a few ways to total discounted price values.
            final List<BigDecimal> prices = Arrays.asList(
                  new BigDecimal("10"), new BigDecimal("30"), new BigDecimal("17"),
                  new BigDecimal("20"), new BigDecimal("15"), new BigDecimal("18"),
                  new BigDecimal("45"), new BigDecimal("12"));

Suppose weere asked to total the prices greater than $20, discounted by 10%.
Let's do that in the habitual Java way first.

                  BigDecimal totalOfDiscountedPrices = BigDecimal.ZERO;
                  for(BigDecimal price : prices) {
                     if(price.compareTo(BigDecimal.valueOf(20)) > 0)
                         totalOfDiscountedPrices =
                           totalOfDiscountedPrices.add(price.multiply(BigDecimal.valueOf(0.9)));  
                    }
              System.out.println("Total of discounted prices: " + totalOfDiscountedPrices);

That's familiar code; we start with a mutable variable to hold the total of the discounted prices. We then loop through the prices, pick each price greater than $20, compute each item's discounted value, and add those to the total.
Finally we print the total value of the discounted prices.

### A Better Way, Again
Now we can do better—a lot better. Our code can resemble the requirement specification. This will help reduce the gap between the business needs and the code that implements it, further reducing the chances of the requirements being misinterpreted.
Rather than tell Java to create a mutable variable and then to repeatedly assign to it, letts talk with it at a higher level of abstraction, as in the next code.

         final List<BigDecimal> prices = Arrays.asList(
                new BigDecimal("10"), new BigDecimal("30"), new BigDecimal("17"),
                new BigDecimal("20"), new BigDecimal("15"), new BigDecimal("18"),
                new BigDecimal("45"), new BigDecimal("12"));

        final BigDecimal totalOfDiscountedPrices = prices.stream()
                .filter(price -> price.compareTo(BigDecimal.valueOf(20)) > 0)
                .map(price -> price.multiply(BigDecimal.valueOf(0.9)))
                .reduce(BigDecimal.ZERO, BigDecimal::add);

        System.out.println("totalOfDiscountedPrices:: "+totalOfDiscountedPrices);

Let's read that aloud—filter prices greater than $20, map the prices to discounted values, and then add them up. The code flows along with logic in the same way weed describe the requirements.

Instead of explicitly iterating through the prices list, we're using a few special methods

these methods take an anonymous function—a lambda expression—as a parameter, within the parentheses ().  We invoke the reduce() method to compute the total on the result of the map() method.

The looping is concealed much like it was under the contains() method. The map() method (and the filter() method), however, is more sophisticated. For each price in the prices list, it invokes the provided lambda expression and puts the
responses from these calls into a new collection. The reduce() method is invoked on this collection to get the final result.

## The Big Gains of Functional-Style Code

* We avoided explicit mutation or reassignment of variables, which are often sources of bugs and result in code that's hard to make concurrent. In the imperative version we repeatedly set the totalOfDiscountedPrices variable within the loop. In the functional-style version, there is no explicit mutation in our code. Fewer mutations leads to fewer errors in code.
* • The functional version can easily be parallelized. If the computation was time consuming, we can easily run it concurrently for each element in the list. If we parallelized the imperative version, weed have to worry about concurrent modification of the totalOfDiscountedPrices variable. In the functional version we gain access to the variable only after itts fully baked, which removes the thread-safety concerns.
* • The code is more expressive. Rather than conveying the intent in multiple steps—create an initial dummy value, loop through prices, add discounted values to the variable, and so on—we simply ask the list's map() method to return another list with discounted values, and sum it.
* • The functional-style version is more concise; it took us fewer lines of code to achieve the same result as the imperative version. More concise code means less code to write, less code to read, and less code to maintain—

* The functional-style version is intuitive—code reads more like how weed state the problem—and itts easier to understand once weere familiar with the syntax. The map() method applies the given function (which computes the discount) to each element of the collection and produces the resulting collection, as we see in the following figure.

With Java 8, we can now intermix functional and OO styles of programming quite effectively. We can continue to use the OOP style to model domain entities, their states, and their relationships. In addition, we can model the behavior or state transformations, business workflows, and data processing as a series of functions to form a function composition.

## Why Code in the Functional Style?
We saw the general benefits of the functional style of programming, but is it worth picking up this new style? Should we expect a marginal improvement, or is it life altering? Those are genuine questions that we need answered before we commit our time and effort.

### Iteration on Steroids
We write iterations all the time to process a list of objects and to work with sets and maps. The iterators we're used to in Java are familiar and primitive, but not simple. Not only do they take a few lines of code to work with; they're
also quite hard to compose. How do we iterate and print each element in a collection? We could use a for loop. How do we select some elements from a collection? With the same for loop, but some extra mutable variables have to step in to support the operation. Now after selecting the values, how do we reduce the results to a single
value, such as a minimum, a maximum, or an average? More looping, more
mutable variables.

Java now provides specialized internal iterators for various operations: one to simply loop, one to map data values, one to filter out select values, one to reduce, and several convenience functions to pick the min, the max, the average, and
so on. In addition, these operations nicely compose so we can combine a variety of them to implement the business logic with greater ease and less code. When we're done, the code is easier to understand, as it logically flows
thought the sequence described in the problem.

### Enforcing Policies
Policies rule enterprise applications. For instance, we may have to ensure an operation has proper security credentials. We may have to ensure that transactions run fast and update audit trails properly. These tasks often turn into mundane service-tier code like the following pseudocode form:

            Transaction transaction = getFromTransactionFactory();
                   //... operation to run within the transaction ...
             checkProgressAndCommitOrRollbackTransaction();
             UpdateAuditTrail();
There are two issues with this kind of approach. First, it often leads to duplication of effort and, in turn, increases maintenance cost. Second, it's easy to forget about exceptions that may be thrown in the application code, thus jeopardizing the transaction lifetime and the update of audit trails. We could implement a proper try and finally block, but every time someone touches that code, we'd have to reverify that it's not broken.

Alternatively, we could get rid of the factory and turn this code on its head. Instead of receiving a transaction, we could send the processing code to a well-managed function, like so (in pseudocode):
            runWithinTransaction((Transaction transaction) -> {
              //... operation to run within the transaction ...
           });
This is such a small step with a huge savings. The policy to check the status and update the audit trails is abstracted and encapsulated within the runWithinTransaction() method. To this method we send a piece of code that needs to
run in the context of a transaction. We no longer have to worry about forgetting to perform the steps or about the exceptions being handled well. The policyenforcing function takes care of all that.

### Hassle-Free Concurrency
What if there is no difference between sequential and concurrent code, and the effort to run it sequentially versus concurrently is merely the flip of a switch to clearly express our intent?

### Telling the Story
So much is lost in the translation between what the business wants and how the code implements it. The bigger that gap, the greater the chance of errors and higher the cost of maintenance. If the code reads more like the way the business states the problem, it becomes easier to read, easier to discuss with the business folks, and easier to evolve to meet their changing demands.

For instance, you hear the business say, “Get the prices for all the tickers,find the prices that are less than $500, and total the net asset value of only the stocks that make the cut.” Using the new facilities available, we can write
something like this:

     tickers.map(StockUtil::getprice).filter(StockUtil::priceIsLessThan500).sum()

### Separation of Concerns

A common need in applications is the separation of the core computations from the fine-grained logic the computations depend on. For example, an order-processing system may want to apply different tax computations based on the origin of transaction. Separating the tax-computation logic from the rest of the processing will help us create more reusable and extensible code.

In OOP we call this separation of concern and often use the strategy pattern to solve it. The effort typically involves creating one or more interfaces and a bunch of classes to implement them.

We can achieve the same now, but with far less code. And we can try out our design ideas really fast without being bogged down by a hierarchy of code that we have to lay out first.

### Delaying Evaluation

When creating enterprise applications, we may have to interact with web services, make database calls, process XML…the list goes on. There are so many operations that we have to perform, but not all of them are necessary all the time. Avoiding some operations or at least postponing the ones that don't have to be performed yet is one of the easiest ways to improve performance and application start-up or response time.

It's a simple goal, but one that may be quite hard to implement using a pure OOP approach. We would have to fuss with object references and null checks to postpone initialization of heavyweight objects, for instance.

Alternatively, we can minimize our effort and make the intent more explicit by using the new Optional class and the functional-style API it provides

### Improving Testability
Fewer things tend to break in code that has few moving parts. By nature, functional-style code is more resilient to change and requires relatively less testing effort.

## Evolution, Not Revolution
To reap the benefits of functional style, we don't have to switch over to another language; we simply have to change the way we use Java.

Languages like C++, Java, and C# started out with support for imperative and object-oriented programming. Now all these languages also embrace the functional style of programming. We just saw examples of these two styles and discussed the benefits we derived from the functional style. Now let's look into some key concepts and practices that will help us adopt the new style.

### Be Declarative
At the core of the familiar imperative style are mutability and commanddriven programming. We create variables or objects and modify their state along the way. We also provide detailed commands or instructions to execute, such as create a loop index, increment its value, check if we reached the end, update the nth element of an array, and so on. It made sense for us to program this way in the past due to the nature of the tools and the hardware limitations.

We saw how the declarative use of the contains() method—when used on an immutable collection—was far easier to work with than the imperative style.All the hard work and the lower-level details were moved into the library function and we donnt have to deal with those details. We would prefer doing everything this way if it were only easier. Immutability and declarative programming are the essence of the functional style of programming, and Java now makes them quite approachable.

### Promote Immutability

Mutable code has many moving parts. The more things change, the easier it is for components to break and for errors to creep in. Code where multiple variables change is hard to understand and quite difficult to parallelize. Immutability removes all these problems at the root.

Java supports immutability but does not enforce it—but we can. We need to change our old habits of mutating objectss states. As much as possible, we must use immutable objects. When declaring variables, fields, and parameters, lean toward declaring them final, following the sage advice “Treat objects as immutable” from Effective
Java , by Joshua Bloch.

When creating objects, promote immutable objects such as the String class. When working with collections, create immutable or unmodifiable collections using functions like Arrays.asList() or the Collections classss unmodifiableList() method,
for example. By avoiding mutability we can create pure functions—that is, functions with no side effects.

### Avoid Side Effects
Imagine writing a piece of code to go out to the Web to fetch a stock price and then update a shared variable. If we have a number of prices to fetch, we're forced to run these time-consuming operations sequentially. If we resort to multithreading, then we have to burden ourselves with threading and synchronization issues to prevent race conditions. The net result is poor application performance and/or lack of sleep trying to manage multiple threads. We can totally eliminate the problems by removing the side effect.

A function with no side effects honors immutability and does not change its input or anything in its reach. These functions are easier to understand, have fewer errors, and are easier to optimize. The lack of side effects removes any
concerns of race conditions or simultaneous updates. As a result we can also easily parallelize execution of such functions

### Prefer Expressions Over Statements
Statements are stubborn and force mutation. Expressions promote immutability and function composition. For example, we first used the for statement to compute the total of discounted prices. This version promoted mutation and verbose code. By switching over to the more expressive declarative version using the map() and sum() methods, which are expressions, we
avoided mutations and were able to chain or compose functions.

It's better to design with expressions and use them more than statements in our code. This will now make the code concise and easier to understand. The code will flow logically, in the same order in which we would state the problem.
The concise version is easier to change if the problem changes.

### Design with Higher-Order Functions

Unlike some functional programming languages, such as Haskell, that enforce immutability, Java lets us modify variables at will. In that regard Java is not, and will never be, a pure functional programming language. However, we can write code in the functional style in Java by using higher-order functions.

A higher-order function takes the concept of reuse to the next level. Instead of solely relying on objects and classes to promote reuse, with higher-order functions we can easily reuse small, focused, cohesive, and well-written functions.

In OOP we're used to passing objects to methods, creating objects within methods, and returning objects from within methods. Higher-order functions do to functions what methods did to objects. With higher-order functions we can
* • Pass functions to functions
* • Create functions within functions
* • Return functions from functions
We already saw an example of passing a function to another function, and we'll see examples of creating and returning functions later. Let's look at our “passing a function to a function” example again.
         prices.stream()
               .filter(price -> price.compareTo(BigDecimal.valueOf(20)) > 0)
               .map(price -> price.multiply(BigDecimal.valueOf(0.9)))
               .reduce(BigDecimal.ZERO, BigDecimal::add);
In this example we're sending a function, price -> price.multiply(BigDecimal.valueOf(0.9)), as an argument to map. The function being passed is created just in time, at the point of call to the higher-order function map. Generally a function has a body, a name, a parameter list, and a return type. The just-in-time function created here has a parameter list followed by an arrow (->), and then the short body. The type of the parameter may be inferred by the Java compiler here
and the return type is implicit. This function is anonymous; it has no name.
Rather than referring to these as anonymous functions, we call them lambda expressions.

Passing anonymous functions is not a totally unknown concept in Java; we're used to passing instances of anonymous classes. If our anonymous class had only one method, we still had to go through the ceremony of creating a class,
albeit anonymous, and instantiating it. Instead we can now enjoy a lightweight syntax in Java with lambda expressions. Additionally, we're accustomed to abstracting concepts with objects. Now we can combine that with abstracting
behavior using lambda expressions. 

## A Little Sugar to Sweeten

In the past we've used a number of interfaces that only have single methods: Runnable, Callable, Comparable, and so on. These interfaces are common in the JDK library and often appear where just a single function is expected. All these existing library methods that expect a single method interface can now accept lightweight functions, thanks to the brilliant syntax sugar provided though functional interfaces.

A functional interface is an interface with one abstract—unimplemented— method. Again think single-method interfaces like Runnable, Callable, Comparable, and so on, which all fit that definition. JDK 8 has more of these types of interfaces—Function, Predicate, Consumer, Supplier, and so on (for a summary of the starter set of functional interfaces

We can mark a functional interface with the @FunctionalInterface annotation. The compiler does not require this annotation, but it is helpful to explicitly state the purpose that the interface serves. Furthermore, if we mark an interface with this annotation, the compiler will enforce the rules for the interface to qualify as a functional interface.
If a method takes a functional interface as a parameter, then we can pass
the following:
* • An anonymous inner class, the old-fashioned way (but why would we?)
* • A lambda expression, like we did when we called the map() method
* • A method or constructor reference (as weell see later)
The compiler readily accepts a lambda expression or a method/constructor reference as an argument if the method's corresponding parameter is a reference to a functional interface. 

When we pass a lambda expression to a method, the compiler will convert the lambda expression to an instance of the appropriate functional interface. This conversion is not a mere generation of an inner class in place. The synthesized method of this instance conforms to the abstract method of the functional interface that corresponds to the argument. For example, the map() method takes the functional interface Function<T, R> as its parameter. In a call
to the map() method, the Java compiler synthesizes it, as the following figure shows.
![stream internal](https://github.com/harinathatechnical/Java8/blob/images/stream_sample.PNG)

The parameters of the lambda expression must match the parameters of the interface's abstract method. This synthesized method returns the lambda expression's result. If the return type doesn't directly match that of the abstract
method, the synthesized method may convert the return value to a proper assignable type.
