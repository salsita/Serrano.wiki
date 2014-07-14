The text below describes how the SSL interpreter processes and interprets the code. 
Then is describes the errors that may arise and in the end it documents all the commmands with their precise arguments.

# Overview
The interpreter works in two steps. First, it  [transforms](https://github.com/salsita/Serrano/wiki/SSL-Interpreter-Spec#1-grammar-simplification) all the selectors and various shortcuts into their command equivalents. The goal of this step is to simplify the grammar and unify the interpretation.

Then, it simply [interprets](https://github.com/salsita/Serrano/wiki/SSL-Interpreter-Spec#2-interpretation) the instructions. 

# 1. Grammar simplification
[Syntactic sugar](http://en.wikipedia.org/wiki/Syntactic_sugar) is a construction that makes the code shorter and more readable. The use of syntactic sugar is optional and both sugar and the construction it will be transformed into DO conform to the grammar of the language. **Note: i think it's easier than making separate grammar for this step, discuss with Roman**

In this step we need to transform all the selectors and other shortcuts (that are just a syntactic sugar) into commands. 

Transformations are following:
* `['$selector']` -> `['!jQuery', 'selector']`
* `['~selector', ...]` -> `[['!jQuery', 'selector'], ['!arr'], ...]`
* `['=selector', ... ]` -> `[['!jQuery', 'selector'], ['!call', 'text'], ...]`
* `['$selector', ...]` -> `[['!jQuery', 'selector'],...]`
* `[..., command-with-no-explicit-arguments,... ]` -> `[..., [command-with-no-explicit-arguments],... ]` 

Notice, that after syntactic sugar replacement, the [scraping language grammar](https://github.com/salsita/Serrano/wiki/Scraping-Language-Spec#scraping-instruction) has been reduced.

Now we don't need the term selector anymore and the intruction is defined this way:

    instr = '[' <cmd> [ ',' <chained-cmds> ] ']'

The rest of the grammar is the same. 

Notice: now an instruction in a simple array of commands.

# 2. Interpretation
After we managed to simplify the grammar, we can start interpreting it.
For that, we have to explain a few key concepts: command [chaining](https://github.com/salsita/Serrano/wiki/SSL-Interpreter-Spec#chaining), [command-to-function correspondence](https://github.com/salsita/Serrano/wiki/SSL-Interpreter-Spec#functions), function interpretation and implicit argument redistribution. 

##  Chaining
We say that a pair of commands in an instruction is _chained_ iff the commands are right next to each other.
We denote it `<command1, command2>`. We can also say that `command1` is chained with `command2`. Command to the left is called the _previous_ command and command that is to the right is called the _following_ command. In this pair, `command1` is the previous command and `command2` is the following command. 
We can also extend the meaning and say that an instruction is an _array of chained commands_.

Eg. in an instruction `instr := [cmd1,cmd2, cmd3]` there is a chained pair `<cmd1, cmd2>`, and also` <cmd2, cmd3>`, but `<cmd1, cmd3>` is **not** a chained pair.

What the interpreter does is that it takes chained commands, one after another, evaluates the previous command and then supplies the first argument of the following command with the return value of the previous command (plus, naturally, appends all the original arguments of the command).
This first argument is also called _implicit argument_.

In fact, it is a little more complicated, but only a little. The interpreter takes the result of the previous command and then looks at the next command. Each command corresponds internally with a function. So the interpreter searches for a function in a [function lookup table](https://github.com/salsita/Serrano/wiki/SSL-Interpreter-Spec#functions). If the function is not found, throws an error. If it is found, then it looks at the [function signature](https://github.com/salsita/Serrano/wiki/SSL-Interpreter-Spec#function-signatures).
This signature tells the interpreter some details about how  this function should be executed. Then it executes the function with given parameters and goes on with processing another command in a chain...

## Functions
As explained above, every command corresponds with a function that is stored in a [function lookup table](https://github.com/salsita/Serrano/wiki/SSL-Interpreter-Spec#function-lookup-table).
Every function consists of [function signature](https://github.com/salsita/Serrano/wiki/SSL-Interpreter-Spec#function-signatures) and function code. Function code is simply the underlying javascript function itself.

### Function lookup table
Is implemented as an object and has the following structure:

    functions = {
        'functionName' : {
             'argumentCount': '1-3,5',
             'forEachable': true,
             'rawArguments': [2],
             'code': function(){
             // this is the function code
             }
        },
        'functionName2': { ... }
    };


### Function signature
Every function and has a _signature_  that helps compiler perform syntactic check and prepare arguments in a suitable way. Useful view is that a function signature is a set of command properties.

Function signature consists of 3 properties:

* argumentCount (default "1-")
* forEachable (default True)
* rawArguments (default [])
* returnsValue (default true)

Parameter _argumentCount_ denotes a number of arguments a function takes. In the same format we denote to the printer numbers of pages to be printed e.g. "1,3,5-7,9,15-". This is very useful when the compiler performs syntactic analysis so that it instantly knowns whether the function has been called correctly.

When interpreting chained commands, the previous command may return an array. In some cases the following command takes the whole array and does its work with it, but in some cases the command is programmed only for taking a single value argument instead of the whole array. In this case, the corresponding function can inform the interpreter about it and then the interpreter loops through the array with a foreach-loop and always passes one item at-the-time to the following function. 
Then it stores the result in form of an array. This behavior is stated by setting _forEachable_ to true (that is the default choice). 

And finally, in some cases we want to supply a function with an array of arguments that is **not** to be interpreted. In those cases we have to denote the position of arguments that should be passed raw - without interpreting. This is when _raw_ array is used. 

## Implicit argument redistribution
In some cases we need to redistribute the same implicit argument into multiple commands.
An example of this is:
`[["getVal", "x"],[ "!and", [ "!lt", 5], [ "!gt", 2]]] // returns true iff 2 < x < 5 `

in this case the command _and_ needs to call two commands and pass them the value of x.
It can be done in with a function evalCommand(). 

### Functions evalCommand() and evalInstruction()
These helper functions can be called by other functions, but do not have a corresponding command.
They should be used with extreme caution - like the actual eval() in in javascript should.

Syntax is this:

    evalCommand(implicitArgument, command)
    evalInstruction(instruction)

example usage:

    evalCommand(x,["!lt", 10]); // returns true iff x < 10


# Errors
An error can occur on multiple levels. 
There is a list of them below. All the errors are handled via writing a log into the javascript console.

1. InvalidJSONError
_The JSON file is invalid._
Occurs when an interpreter didn't get the JSON file in a correct format. In this case, there is no chance of interpreting anything, so the interpreting stops.

2. NotImplementedError
_Function does not exist._
Occurs when the interpreter calls a function that is not implemented. Interpreter skips this scraping instruction and goes on with the next one.

3. WrongArgumentError
_The JSON file is valid, but some expressions are not._
I.e. invalid argument has been passed to a command or the number of parameters is invalid.
Then skip the scraping instruction, leave a console log and process the next one.

4. TypeError
_JSON contains not expected type._
Object instead of an array, integer instead of command name,...
4. RuntimeError
_The error occured in the function while processing._
Function throws this error containing an error message. Interpreter goes on with the next instruction.


# Commands
As stated above, each command corresponds with one function.

Commands are shown in examples in [Scraping Language Spec](https://github.com/salsita/Serrano/wiki/Scraping-Language-Spec). Below is a more formal list of them with their arguments and 
`TODO UNFINISHED`

### Example notation: 
`functionName(forEachable arg1, raw arg2, arg3)`
this function notation means that the first argument is foreachable and the second one should be passed as raw. 

`bar(arg1,...) `
this function notation means that function _bar_ takes an unlimined number of arguments


## Basic commands
*  `getVal(forEachable keys)`
returns an item or an array of items that correspond to the keys.

* `setVal(value, key)`
sets a value _value_ to item with key _key_. If the key does not exist, create new key.
returns the value

## Array manipulation
`todo` splice
* `arr(raw arg)`
Converts jQuery object into array.

* `at(array, index)`
returns an element that is at the _index_-th place.

* `at(array, indices)` 
returns array of elements with given indices. **will need manual foreach after all.**

* `concat(array1,...)`
takes unspecified number of arrays and merges them together.

* `first(array)` returns the first item in array. A shortcut for `at(array,0)`.

* `last(array)` returns the last element in array. A shortcut for `at(array, len(array)-1)`

### Aggregation functions

* `sum(numbers)`
* `avg(numbers)`
* `min(numbers)`
* `max(numbers)`

## String manipulation
replace, join, split, trim, lower, upper, len, join, substr

## Arithmetics
+,-,*,/
These functions are quite intuitive. Let's use a shortcut "op" or all these operations.

`op(a, b)` if _a_ and _b_ are scalars, return (a op b). If _a_ is an array and _b_ is a scalar, return an array where i-th place contains (_a_[i] op _b_). If both _a_ and _b_ are arrays, then return an array where i-th place contains (_a_[i] op _b_[i]).

## Conditions and condition-related commands

### Comparisons (lt, le, gt, ge, eq, neq)
Let's use the shortcut "cmp" for all those options. We have two variants.
* `cmp(leftValue, rightValue)`
* `cmp(selector, raw leftValueSelector, rightValue)` leftValueSelector is a string that starts with "$" - like a normal selector. `cmp` composes a _newSelector_ from _selector_ and _leftValueSelector_ and invokes 
`cmp(newSelector, rightValue)`
 

**Q: how am I supposed to denote that cmp takes raw 2nd and 3rd argument when getting 3 values while taking no raw arguments when taking 2 values? Posiible solution: everything is taken raw...**

### Existence tests
empty, nempty, exists, nexists

* `exists(arg)` is equivalent to `(arg !== undefined && arg !== null)`
* `nexists(arg)` is a shortcut for `exists(arg)`

* `empty(arg)` is equivalent to `('length' in Object.keys(arg) ? 0 === arg.length : 0 === Object.keys(arg))`
* `nempty(arg)` is a shortcut for `!empty(arg)`


### Logical operators (and, or, all, any)
Functions (mathematically speaking, logical operators) `and` and `all` are the same and we have two names for them just for programmer convenience.
Same applies for the `or`/`any` function pair.
Let's use the shortcut "op" for all those commands.

**Q on Roman: how to denote that the function takes an unlimited number of raw arguments? Idea: use the same syntax as for the number of arguments**

* op(raw condition1, raw condition2,...)
Explanation: conditions are raw because there may be an argument that is passed to the operation (the selector, that is used when conditions take three arguments) and it has to be redistributed among them.


### Code branching
* `if(condition, raw if-body)`
* `if(condition, raw if-body, raw else-body)`

Note: the if-body and else-body need to be raw, because based on the condition only onw of these arguments will be evaluated.

**this may require NOOP command -> what if I want to do several things in the if-body?**

### Filtering
* `filter(foreachable obj, raw condition)`. The _obj_ needs to be passed as the first argument for _condition_, hence the _condition_ must be raw.
* `indices(foreachable obj, raw condition)` Very similar to `filter`, only it returns arrays of indices of items that passed the criterion rather then an array of items.

## Unsorted
### apply and call
* `apply(object, method , raw arguments)`
similar to the native javascript method `apply`. Executes a method `method` on an object `object` with an array of arguments given as `arguments`

* `call(object, method)
is a shortcut for `apply(object, method, [])`

### Accessing object properties
* `prop(object, property)`
* `len(object))` is a convenience shortcut for `prop(object, 'length')`