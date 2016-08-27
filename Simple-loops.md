**Disclaimer: the code samples are written in a Java-like, simplified syntax. You will need to search how this is done in your favourite programming language. Once you find out, please give back by adding the code samples in your favourite programming language ** 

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

## Issues

This example has a few clean code issues:

* **Unclear intent**: the part of the code that stands out is the _for_ statement. But the _for_ statement is only a tool to obtain something. To understand the intent, one has to read all the code inside the loop
* **Verbose**: at least three lines of code are needed for the loop. The shortened version is slightly better but still not great
* **Tendency to grow**: we rarely see only one line of code in a _for_ loop. The usual examples contain much more than that, and the real life examples from production code make no exception.

## Clean code alternatives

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