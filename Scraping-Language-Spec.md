The text below is an attempt to take the original ideas from [here](https://github.com/salsita/Serrano/wiki/Scraping-meta-language) and turn them into more formal specification, based on which one can implement an interpreter of the language.

## Introduction

For syntax of the scraping metalanguage we decided to use JSON, because we'll write interpreter of the metalanguage in JavaScript, and with JSON we don't need to implement JSON parser. (Nested) objects, arrays, strings, numbers, ... all come for free as part of JSON notation / parser.

The smallest piece of scraping code in this document is called [instruction](#scraping-instruction). The instruction is a guideline for extracting single piece of data from examined page, this piece of data will be the returned value.

We usually want to scrape more pieces of data from single examined page at once, and get them back to processing JavaScript code as a structured object with its properties set according to the scraping instructions. Therefore we need a way how to group the scraping instructions into higher logical [units](#scraping-unit), that allow us to specify the structure of the returned object. Due to the fact, that many pages nowadays use AJAX requests to fill in data in the page, we may need to wait for some element in the page to appear before we start executing the scraping instructions for given page. So part of the scraping unit is also an option for defining what to wait for and how long. The returned value of scraping routine is not a data object directly, but a promise. Finally, many times we find handy to use temporary variables for storing values, that we then re-use in scraping instructions many times, or based on which we branch the scraping code. For performance reasons and for better code readability, we decided to make working with the temporary variables part of the scraping unit definitions.

Our programs and browser extensions often times need to support data-scraping from several pages. Therefore we need some way how to organise all the per-site scraping units into scraping [documents](#scraping-document). The scraping documents are mapping between supported sites / domains to scraping units (that define what to do on given site / page).

## Scraping instruction

Scraping instruction defines what sequence of operations needs to be performed in order to get the resulting output value. The sequence is encoded as an array. It starts with either command or selector (that is shortcut for command selecting specified elements from document DOM). Then it may be followed with chained commands.

Selector is jQuery selector (i.e. a string) that specifies initial set of HTML elements, on which the subsequent commands will be executed.

Each command has its name and can take zero to many (unspecified) number of arguments. The number, type, syntax and semantic of the arguments is left to be specified individually for each command. Among the arguments, we want to support results of nested instructions. The nested instructions are then encoded as nested array in the instruction sequence.

In order to ease reading of the scraping instructions, we include support for command chaining. Unless we state explicitly otherwise, all the commands are chain-able. If there exists result of previous commands in the chain, next command will take this result as its first argument, and may take more explicit arguments as needed.

Each command should work on single value. When it happens that explicit or implicit input argument is an array-like object, the operation will be performed on each item of the array individually  (i.e. all commands use implicit `forEach` loop).  Unless we state explicitly otherwise, all the commands support implicit `forEach` looping.

Below is formal language definition of the scraping instruction:

    scrap-instr = <instr>             // scraping instruction is single instruction
    
    instr = '[' ( <sel> | <cmd> ) [ ',' <chained-cmds> ] ']'
                                      // instruction is an array with (processed) selector / command,
                                      //   optionally followed with chained commands
    
    sel = string                      // selector is a (decorated) jQuery selector string
    
    cmd = <cmd-name> | ('[' <cmd-name> [ ',' <args> ] ']')
                                      // command is either represented with its name only, or it is
                                      //   an array with command name, optionally followed with arguments
    
    cmd-name = '!' + string           // command name is a plain JavaScript string (that starts
                                      //   with exclamation mark), used in command lookup table
    
    args = <arg1> [ ',' <args> ]      // any number of command arguments, separated with commas

    arg1 = (                          // supported types of command argument are:
             string |                 //   plain string,
             number |                 //   integer or float,
             object |                 //   nested object (useful for "options" parameters),
             array  |                 //   nested array (the interpreter must know that the array argument
                                      //     should not be treated as <instr> type (i.e. evaluated))
             <instr>                  //   result of nested instruction chain (nested array, in fact)
           )
    
    chained-cmds = <cmd> [ ',' <chained-cmds> ]
                                      // chained commands are any number of comma separated <cmd> commands

### Selectors

Whenever first item of the `<instr>` array (main or nested) is a plain string, it can be either command name or selector. If it starts with exclamation mark ***and*** this function name is found in the function lookup table, it is treated as function invocation. In all other cases the string is treated as jQuery selector string.

For convenience we added some jQuery selector decorators that allow short syntax fox commonly used (selector, command, ...) groups. Please refer to the [Supported commands](#supported-commands) section for better understanding of the groups.

#### Decorator `=`

Selector that starts with equal sign, i.e. the instruction looks like this: `[ "=selector", ... ]`, is treated as: `[ "selector", [ "!call", "text" ], ... ]`. That is selecting the specified element and invoking `text()` method on the jQuery result.

### Conditions

Conditions are special `<instr>` sub-instructions that return boolean value (`true` or `false`) and have fixed number of parameters. The conditions are used either in code branching, or for filtering (see [commands](#supported-commands)).  Conditions commands are chain-able, so that you can write `[arg1, "!lt", arg2]` to express that you test `(arg1 < arg2)`, instead of having to use prefix notation `["!lt", arg1, arg2]`. So, actually, you can choose what syntax you like better.

#### Existence tests

Existence tests are: `!exists`, `!nexists`, `!empty`, `!nempty`. All of them take one `<arg1>` parameter.

Test `!exists` returns `true` iff equivalent `(arg !== undefined && arg !== null)` JavaScript test returns `true`. Command `!nexists` is the negation of the `!exists` condition. Note that we work with jQuery selectors here, so until you select specific item from the array jQuery returns, you'll probably need use `!nempty` test for checking if the element defined with jQuery selector exists or not.

Test `!empty` returns `true` iff equivalent `('length' in Object.keys(arg) ? 0 === arg.length : 0 === Object.keys(arg))` JavaScript test returns `true`. Condition `!nempty` is the negation of the `!empty` condition.

#### Comparisons

Comparisons tests are: `!lt`, `!le`, `!gt`, `!ge`, `!eq`, `!neq`. All of them take two `<arg1>` parameters. All of them are chain-able, so you can use (commonly used) infix notation.

When the commands are evaluated to `true` (corresponding JavaScript tests):
* `!lt`: `(arg1 < arg2)`,
* `!le`: `(arg1 <= arg2)`,
* `!gt`: `(arg1 > arg2)`,
* `!ge`: `(arg1 >= arg2)`,
* `!eq`: `(arg1 == arg2)`,
* `!neq`: `(arg1 != arg2)`

#### Complex conditions

You can combine any number of existence conditions and comparison tests using `!and` or `!or` operators. These operators are (in terms of our language specification) `<cmd>` commands with two arguments. Both the operators are chain-able, to allow infix syntax. If infix syntax used, the operators are evaluated from left to right, there is no special operator precedence! To define evaluating ordering, use prefix notation. Both operators take two arguments, these arguments are either elementary condition (i.e. `<instr>` type), or partial result of condition combination (`true` or `false`).

Operator `!and` has the same behavior as Javascript `&&` operator, `!or` is equivalent to `||`.

#### Examples

    [ "!nempty", ".myClass" ]   // checks if there is some element with `myClass` class
    [ ".myClass", "!nempty" ]   // equivalent
    
    [ "!lt", 0, 1 ]             // (0 < 1) test
    [ 0, "!lt", 1 ]             // infix notation

    "!and", [ 0, "!lt", 1 ], [ 3, "!gt", 2 ]    // ((0 < 1) && (3 > 2))
    [ "!lt", 0, 1 ], "!and", [ "!gt", 3, 2 ]    // equivalent, just different notation
    [ 0, "!lt", 1 ], "!and", [ 3, "!gt", 2 ]    // equivalent, just different notation
    
    "!and", [ 0, "!lt", 1 ], [ 3, "!gt", 2 ], "!or", [ 5, "!eq", 5 ]   // (((0 < 1) && (3 > 2)) || (5 == 5))
    [ 0, "!lt", 1 ], "!and", [ 3, "!gt", 2 ], "!or", [ "!eq", 5, 5 ]   // again, equivalent

### Supported commands

All commands described in this section are (in terms of the scraping language specification) of `<cmd>` type.

All commands are chain-able, if not explicitly stated otherwise. That means that if the command takes *n* arguments (and it is ***not*** the first command of the instruction (sub-)chain), then the first one may be supplied in form of return value of previous command(s). If that's the case, then the number of arguments that follow the command name is reduced to *n-1*.

If the command is expected to work on a basic type (e.g. simple string), but an array-like object is provided as input parameter (e.g. using command chaining described above), the operation will be applied to all elements of that array individually, using `forEach` approach implicitly.

#### Setting and getting temporary values

There are two commands for working with temporary variables: `!setVal` and `!getVal`. For these commands the implicit `forEach` looping rule is ***not*** applied.

Command `!setVal` stores provided `<arg1>` value (first explicit argument / implicit (when chained)) under provided name (second explicit argument / first explicit argument (when chained)). The name argument is of `string` type. If the name was already used (i.e. temporary variable with that name already exists), its value is updated with new value. Returning value of `!setVal` command is the stored value, that can be used for following chained command.

Command `!getVal` returns value previously stored with `!setVal`. Command `!getVal` is ***not*** chain-able, when used in the middle of the command chain, result value of previous commands of that chain will be dropped and replaced with return value of `!getVal` command! Command `!getVal` takes one (explicit) parameter, it is the name of the variable, value of which we want to get. Type of this name argument is always plain `string`. If there is no such variable available, the return value is `undefined`.

Examples:

    [ "!setVal", 0, "zero" ]      // instruction with single command that stores value 0 under name zero,
                                  //   the returned value of this command is 0,
                                  //   there can be chained command using this returned value further
    
    [ ..., "!setVal", "val" ]     // setVal is now not the first command in the chain, so it stores the result
                                  //   of previous command chain under name val;
                                  //   again, this command may be followed with another chained command
    
    [ "!getVal", "val", ... ]     // instruction starting with command getting the value of previously stored
                                  //   variable val, possibly followed with another chained command

#### Accessing object properties

Command `!prop` is used for accessing object property of given name. The command takes two arguments: first one is either of `<sel-str>` or `<instr>` type and defines on which (set of) object(s) we'll be selecting the property from; second argument is of plain `string` type and defines property name. The first argument can be implicit when the `!prop` command is chained. Implicit `forEach` loop rule applies here in case the first argument is array-like object. If requested property doesn't exist, the returned value is `undefined`.

Examples:

    [ "!prop", ".myClass", "innerHTML" ]   // instruction with single command extracting "innerHTML" property
                                           //   from all objects with "myClass" class
    [ ".myClass", "!prop", "innerHTML" ]   // same, infix syntax
    
    [ ..., "!prop", "innerHTML", ... ]     // chained
    
    [ "!prop", [ ... ], "innerHTML", ...]  // explicit <instr> argument (prefix chaining)

#### Invoking object methods

Similar to accessing object properties, we want to be able to invoke arbitrary methods on provided (set of) object(s). When working with jQuery object sets, many functions one can invoke on the objects don't take any input arguments. On the other hand, we want to be able to invoke functions that do have arguments. For this reason, we have two commands here: `!call` simply invokes method with provided name (with no arguments), while `!apply` take extra `array` argument that holds the method input arguments.

The `!call` command takes `<sel-str>` or `<instr>` argument defining where to invoke the method, and `string` argument defining the name of the method to be invoked there.  If given method does not exist on specified object, the returning value is `undefined`. Otherwise the returning value is what the invoked method returns.

The `!apply` command has one more argument compared to `!call`. Its type is `array` and items of this array are all passed as input arguments to the invoked method. The `!call` command is in fact the same as `!apply` with extra argument set to empty array `[]`. Please note, that the extra `array` argument is really an `array` argument and is ***not*** interpreted (evaluated) as `<instr>` argument!

Chaining and implicit `forEach` rules apply.

Examples:

    [ "!call", ".myClass", "toString" ]    // invoking toString() method on all elements with "myClass" class
    [ ".myClass", "!call", "toString" ]    // same
    
    [ ..., "!apply", "substr", [ 1 ] ]     // assuming we have an array of strings from previous operation,
                                           //   here invoking (on each string) substr() method,
                                           //   passing 1 as the only input argument to substr() method

#### Filtering

`!filter`

#### Code branching

`!if`  
`!if`, `!else`

#### Result (array) reduction

`!length`  
`!first`  
`!last`  
`!at`

#### Textual operations

`!join`  
`!lower`  
`!upper`  
`!trim`  
`!split`  
`!substr`  
`!replace`

## Scraping unit

`TODO`

## Scraping document

`TODO`

