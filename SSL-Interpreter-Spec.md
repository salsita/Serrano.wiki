The text below describes how the SSL interpreter works, plus in the end, documents all the commmands with their precise arguments.

# Introduction
The interpreter works in two steps. First, it transforms all the selectors and shortcuts defined into their command equivalents.
Then, it simply interprets the instructions. 

Remember: as stated in the [Scraping Language Spec](https://github.com/salsita/Serrano/wiki/Scraping-Language-Spec), everything, even a selector, is a command, under the hood. A command has a head (first item of the array=commname) and a body(the rest).
`['!commname', arg1, ...]`. Instruction is an array of commands (under the hood!), i.e.  `[command, command, ...]`. 

# Syntactic sugar
Using [syntactic sugar](http://en.wikipedia.org/wiki/Syntactic_sugar) is a way of writing more readable code  - it's a kind of shortcut for a longer language construction.

Note: _by definition_ the use of syntactic sugar is optional and both sugar and the construction it will be transformed into DO conform to the grammar. **discuss this with roman, but I believe this is reasonable**

First, before anything else happens, all the [Syntactic sugar](http://en.wikipedia.org/wiki/Syntactic_sugar) in the expression is transformed into a command.

Transformations are following:
* `['$selector']` -> `['!jQuery', 'selector']`
* `['~selector', ...]` -> `[['!jQuery', 'selector'], ['!arr'], ...]`
* `['=selector', ... ]` -> `[['!jQuery', 'selector'], ['!call', 'text'], ...]`
* `['$selector', ...]` -> `[['!jQuery', 'selector'],...]`


# Interpreting
Notice, that after syntactic sugar replacement, the [scraping language grammar](https://github.com/salsita/Serrano/wiki/Scraping-Language-Spec#scraping-instruction) has been reduced.

Now we don't need the word selector any more and the intruction is defined this way:

    instr = '[' <cmd> [ ',' <chained-cmds> ] ']'

The rest of the grammar is the same. 

Notice: instruction in an array of commands.

## Informal algorithm
With some level of abstraction we can say that the commands are processed one after another in a chain and the return value of the previous command is supplied as the first argument of the following command (unless it's undefined). In fact, it is a little more complicated, but only a little. The interpreter takes the result of the previous command and then looks at the next command. Each command corresponds internally with a function. So the interpreter searches for a function in a [function lookup table](https://github.com/salsita/Serrano/wiki/SSL-Interpreter-Spec#functions). If the function is not found, throws an error. If it is found, then it looks at the [function signature](https://github.com/salsita/Serrano/wiki/SSL-Interpreter-Spec#function-signatures).
This signature tell the interpreter some details about how it should be called. Then it calls the function with the parameters and goes on with processing another command...

## Functions
As explained above, every command corresponds with a function that is stored in a [function lookup table](https://github.com/salsita/Serrano/wiki/SSL-Interpreter-Spec#function-lookup-table).
Every function has a [function signature](https://github.com/salsita/Serrano/wiki/SSL-Interpreter-Spec#function-signatures) and the function code. Function code is simply the underlying javascript function itself.

## Function lookup table
Is implemented as an object and look like this:

    functions = {
        'functionName' : {
             'argumentCount': '1-3,5',
             'forEachable': true,
             'raw': [2],
             'code': function(){
             // this is the function code
             }
        },
        'functionName2': { ... }
    };


## Function signatures
Every function and has a _signature_  that helps compiler perform syntactic check and preprocess arguments to it in a suitable way.

For now, in function signature, you can define 3 properties:
* argumentCount (default 1)
* forEachable (default true)
* rawArguments (default []) (array of orders of arguments that should not be evaluated, but passed as-are.

Parameter _argumentCount_ denotes a number of arguments a function takes. In the same format we denote to the printer numbers of pages to be printed e.g. "1,3,5-7,9,15-". This is very useful when the compiler performs syntactis analysis so that it instantly known whether function has been called correctly.

A command may return an array. In some cases the following command takes the whole array and does its work with it, but in some cases the command is programmed only for taking a single value argument instead of an array. In this case the corresponding function can optionally inform the interpreter about it and then the interpreter runs the sholw array through an foreach-loop and always passed one item at a time to the function. This behavior can be forced by setting _forEachable_ to true.

And finally, in some cases we want to supply a function with an array of arguments that is **not** to be interpreted. In those cases we have to denote the position of arguments that should be passed raw - without interpreting. This is the _raw_ array is used. 



## Formal algorithm
**Question for roman: should I write the whole algorithm there? I guess it's about 30-40 lines in pseudocode**

    Input: `expression := [command1, command2, command3,...]`

    firstArgument = undefined
    command = expression.shift()

    while (expression is not empty)
        if (firstArgument)
        // blabhblahblah `TODO` finish

# Errors
An error can occur on multiple levels. 
There is a list of them below. All the errors are handled via writing a log into the javascript console.

1. InvalidJSONError
_The JSON file is invalid._

Occurs when an interpreter didn't get the JSON file in a correct format. In that case, there is no chance of interpreting anything.

2. WrongArgumentError
_The JSON file is valid, but some expressions are not._

I.e. invalid argument has been passed to a command or the number of parameters is invalid.
Then skip the directive, leave a console log and process the next one.

3. RuntimeError
_The error occured in the function while processing._

Function throws this error containing an error message.


# Commands
As stated above, each command corresponds with one function.

Commands are shown in examples in [Scraping Language Spec](https://github.com/salsita/Serrano/wiki/Scraping-Language-Spec). Below is a more formal list of them with their arguments and 

### Example notation: 
`functionName(forEachable arg1, raw arg2, arg3)`
this function notation means that the argument first argument is foreachable and the second one should be passed as raw. 

`bar(arg1,...) `
this function notation means that function _bar_ takes an unlimined number of arguments


## Basic commands
###  mixed getVal(forEachable keys)
returns an item or an array of items that correspond to the keys.

### setVal(key, value)
sets a value _value_ to item with key _key_. If the key does not exist, create new key.
returns the value


## Array manipulation
len, at, first, last 
* concat(array1,...)
takes unspecified number of arrays and merges them together.

### Aggregation functions
sum, avg, min, max

## String manipulation
replace, join, split, trim, lower, upper