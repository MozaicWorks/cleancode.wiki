*Disclaimer: the code samples are written in a Java-like, simplified syntax. You will need to search how this is done in your favourite programming language. Once you find out, please give back by adding the code samples in your favourite programming language* 

# The usual pattern

The typical loop example is:

~~~~~~~~~~~~~~~~~~~~~~~~~~
Object[] aCollection = new Object[5]
for(int i = 0; i<5; i++){
    do_something_with_item(aCollection[i]);
}
~~~~~~~~~~~~~~~~~~~~~~~~~~

It can be shortened if only one statement is included in the for loop:

~~~~~~~~~~~~~~~
for(int i = 0; i<5; i++) do_something_with_item(aCollection[i]);
~~~~~~~~~~~~~~~

An alternative notation found in certain programming languages is:

~~~~~~~~~~~~~~~
for(item in aCollection) do_something_with_item(item);
~~~~~~~~~~~~~~~

[Groovy code](https://github.com/MozaicWorks/cleancode/blob/master/groovy/simple-loops/for_and_each.groovy)

## Issues

This example has a few clean code issues:

* **Unclear intent**: the part of the code that stands out is the _for_ statement. But the _for_ statement is only a tool to obtain something. To understand the intent, one has to read all the code inside the loop
* **Verbose**: at least three lines of code are needed for the loop. The shortened version is slightly better but still not great
* **Tendency to grow**: we rarely see only one line of code in a _for_ loop. The usual examples contain much more than that, and the real life examples from production code make no exception.

## Clean code alternatives

The clean code alternatives are using functional programming construct to better express the intent and write less code. More complex requirements are solved by chaining functions instead of growing the body of the _for_ loop, thus keeping the intent clear. 

These constructs bring additional advantages for parallel programming and optimization, out of scope for this wiki.

### Use _.each()_

The _each()_ method is a function available in more programming languages. 
~~~~~
aCollection.each{item -> do_something_with_item(item)}
~~~~~

with a short version

~~~~~
aCollection.each{do_something_with_item(aCollection)
~~~~~

This method slightly clarifies the intent by placing first the collection on which the operation takes place. It is a bit better than the _for_ loop but not much better.

[Groovy code](https://github.com/MozaicWorks/cleancode/blob/master/groovy/simple-loops/for_and_each.groovy)

### Transform each element of the collection into something else with _.map()_

Let's say we have a collection of user names and want to create a User object for each user name. The classical _for_ loop will look like this:

~~~~~
List<User> users = new List<User>();
for(int i = 0; i < userNames.size(); i++){
    users.add(new User(userNames[i]);
}
return users;
~~~~~

or, in its best version:

~~~~~
List<User> users = new List<User>();
for(userName: userNames) users.add(new User(userName);
return users;
~~~~~

The clean version of this transformation is possible with the _map()_ function. The _map()_ function takes as parameter a function that it calls for each item from the initial collection:

~~~~~
return userNames.map{userName -> new User(userName)}
~~~~~

or, the short version:

~~~~~
return userNames.map{new User(it)}
~~~~~

[Groovy code](https://github.com/MozaicWorks/cleancode/blob/master/groovy/transform-collection/for_and_collect.groovy)

### Apply an aggregation (e.g. +, > ) operation on all elements of the collections with _.reduce()_

Let's assume you have a collection of Employee, each of them has a salary figure and you want to compute the total amount spent monthly on salaries.

The typical solution would be (only short version this time):

~~~~~
BigDecimal amount = 0;
for(employee in employees) amount += employee.salary;
return amount;
~~~~~

_*Note*: There are very rare occasions when it's OK to express money only as BigDecimal - it's an example of 'primitive obsession' code smell. Instead, use a class that contains the currency as well, and encapsulate the operations for addition, subtraction, multiplication etc. in it. Even if you only support one currency today, the time when you have to support multiple currencies will come_

The same operation can be done with the _reduce()_ function. The _reduce()_ function takes a function _aggregator(amountValue, item)_ and returns the result. The code can be written as:

~~~~
return employees.reduce{amountValue, item -> amountValue + item.salary} 
~~~~

[Groovy code](https://github.com/MozaicWorks/cleancode/blob/master/groovy/aggregate-collection-elements/for_and_inject.groovy)

### Find all items that conform to a criteria

Let's keep the previous example and say you need to compute the total salary but only for employees with salary bigger than €2000. We will design it properly this time, with a Money class.

The usual way to do this would be:

~~~~~
Money amount = Money.euro(0);
for(employee in employees){
    if(employee.salary > Money.euro(2000)) amount += employee.salary;
}
return amount;
~~~~~

This code sample is a very good example of how a _for_ loop tends to grow into a slightly bigger mess, soon to become unmaintainable. 

Most programming languages contain a _find()_, _findAll()_ or _filter()_ method that takes as a parameter a boolean function that receives the item from the collection. The above code can be simply written by combining _filter_ and _reduce_:

~~~~
employees.filter{it.salary > Money.euro(2000)}.reduce{amount, item -> amount + item.salary}
~~~~

_*Note*: The value Money.euro(2000) should be quickly replaced by a constant, variable or field._

### Find if all items conform to a criteria

Let's assume you need to check that all employees have a salary bigger than the minimum value of €700. The usual way of doing this is:

~~~~~
Money minSalary = Money.euro(700);
for(employee in employees){
    if(employee.salary < minSalary) return false;
}
return true;
~~~~~

The clean code replacement is done by using the _every()_ method or _reduce()_ with a boolean aggregator. Here's how to use _every()_:

~~~~~
Money minSalary = Money.euro(700);
return employees.every{it.salary < minSalary}
~~~~~

and with _reduce()_:

~~~~~
Money minSalary = Money.euro(700);
return employees.reduce{value, employee -> value && (employee.salary < minSalary)}
~~~~~

The _every()_ function has the advantage that it returns once the first _false_ result is met.

### Find if any item conforms to a criteria

Let's assume you need to find if any employee has a salary bigger than €5000. Again, the typical solution:

~~~~~
Money maxSalary = Money.euro(5000);
for(employee in employees){
    if(employee.salary > minSalary) return true;
}
return false;
~~~~~

The clean code alternative is using _any()_ method or _reduce()_ with a boolean aggregator.

~~~~~
Money maxSalary = Money.euro(5000);
return employees.any{it.salary > minSalary};
~~~~~

~~~~~
Money maxSalary = Money.euro(5000);
return employees.reduce{value, employee -> value || (it.salary > minSalary)};
~~~~~

### Find the first item that conforms to a criteria

Let's keep the previous example, but assume that we need to return the _Employee_ whose salary is greater than €5000. The classical code is:

~~~~~
Money maxSalary = Money.euro(5000);
for(employee in employees){
    if(employee.salary > minSalary) return employee;
}
~~~~~

There's usually a _find()_ method that finds the first item that passes a criteria. Its usage is:

~~~~~
Money maxSalary = Money.euro(5000);
return employees.find{it.salary > minSalary};
~~~~~

## A complex example

_TO DO_

## Conclusion

Once you understand the intent of the loop, it's easy to rewrite it by taking advantage of functional constructs. After a while, they become second nature. But, if you find it hard to do it, first write the _for_ loop and, once it works, refactor it to take advantage of the patterns described above.