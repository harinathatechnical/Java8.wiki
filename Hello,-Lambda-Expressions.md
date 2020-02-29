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

