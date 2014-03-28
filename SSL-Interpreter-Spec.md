The text below describes how the SSL interpreter works, plus in the end, documents all the commmands with their precise arguments.

# Interpreter
The interpreter works in two steps. First, it transformes all the selectors and shortcuts defined into their command equivalents.
Then, it simply interprets the instructions. 

Remember: as stated in the [Scraping Language Spec](https://github.com/salsita/Serrano/wiki/Scraping-Language-Spec), everything, even a selector, is a command, under the hood. A command has a head (first item of the array=commname) and a body(the rest).
`['!commname', arg1, ...]`. Instruction is an array of commands (under the hood!), i.e.  `[command, command, ...]`. 

# Syntactic sugar
Using [syntactic sugar](http://en.wikipedia.org/wiki/Syntactic_sugar) is a way of writing more readable code  - it's kind of shortcut for a longer language construction.

Note: _by definition_ the use of syntactic sugar is optional and both sugar and the construction it will be transformed into DO conform to the grammar. **discuss this with roman, but I believe this is reasonable**

First, before anything else happens, all the [Syntactic sugar](http://en.wikipedia.org/wiki/Syntactic_sugar) in the expression is transformed into a command.

Transformations are following:
* `['$selector']` -> `['!jQuery', 'selector']`
* `['~selector', ...]` -> `['$selector', ['!arr'], ... ]`
* `['=selector', ... ]` -> `['$selector', ['!call', 'text'], ... ]`
* `['$selector',...]` -> `[['!jQuery', 'selector'],...]`
* `[..., '!commandWithoutArguments', ...]` -> `[..., ['!commandWithoutArguments'],...]`

Notice: if the engine did exactly these replacements, we would need  more steps in some cases
(e.g. `['~selector', ...]` -> `['$selector',['!arr'], ... ]` -> `[['!jQuery', 'selector'], ['!arr'] ,...]` -> `[['!jQuery', 'selector'], ['!arr'],...]`).
So these replacements are there for demonstration purposes only and we can make it faster by immediate replacement into the final form in one step.

List of definitive transformations:
* `['$selector']` -> `['!jQuery', 'selector']`
* `['~selector', ...]` -> `[['!jQuery', 'selector'], ['!arr'],...]`
* `['=selector', ... ]` -> `[['!jQuery', 'selector'], ['!call', 'text'], ... ]`
* `['$selector',...]` -> `[['!jQuery', 'selector'],...]`
* `[..., '!commandWithoutArguments', ...]` -> `[..., ['!commandWithoutArguments'],...]`
# Interpreting
With some level of ignorance of details we can say that the commands are processed one after another in a chain and the return value of the previous command is supplied as the first argument of the following command (unless it's undefined). Actually it's not that easy (although pretty close to that) because there command directives some into play.

## Function signatures
Every command corresponds to a function and has a few explicit directives that help compiler make syntactic check a preprocess arguments to them in a suitable way.
These directives are:

* countArguments (default 1)
* forEachable (default true)
* rawArguments (default []) (array of orders of arguments that should not be evaluated, but passed as-are.

Parameter countArguments denotes a number of arguments a function takes. In the same format we denote to the printer numbers of pages to be printed e.g. "1,3,5-7,9".

Sometimes the first argument of an object is an array of objects. In this case, most of the functions don't want to take that array and work with it per se - they prefer that argument to be forEached so that they always get only one element of the array at a time.

And also in some cases we want to supply the function with an array of arguments that is **not** to pre interpreted. In those cases we have to denote the position of arguments that are not to be processed.


Once we have transformed everything into commands, the interpretation is fairly easy.


## Algorithm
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
The JSON file is invalid.
Occurs when an interpreter didn't get the JSON file in a correct format. In that case, there is no chance of interpreting anything.

2. WrongArgumentError
The JSON file is valid, but some expressions are not.
I.e. invalid argument has been passed to a command or the number of parameters is invalid.
Then skip the directive, leave a console log and process the next one.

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