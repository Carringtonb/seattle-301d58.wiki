# Call Stack

* The call stack takes in functions in the order that they will be invoked and stacks all of their related functions on top of them.
* As functions are invoked and get finished with their respected duties, they are removed from the call stack.
* Since the call stack is single, function(s) execution, is done, one at a time, from top to bottom. It means the call stack is synchronous.
* The call stack uses the LIFO principle, which is Last In First Out.
* A stack overflow occurs when there is a recursive function (a function that calls itself) without an exit point. The browser (hosting environment) has a maximum stack call that it can accomodate before throwing a stack error.
