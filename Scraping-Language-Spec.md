The text below is an attempt to take the original ideas from [here](https://github.com/salsita/Serrano/wiki/Scraping-meta-language) and turn them into more formal specification, based on which one can implement an interpreter of the language.

## Introduction

For syntax of the scraping metalanguage we decided to use JSON, since we write interpreter of the metalanguage in JavaScript, and with JSON we don't need to implement dedicated parser for JSON. (Nested) objects, arrays, strings, numbers, ... all come for free as part of JSON notation / parser.

The smallest piece of scraping code in this document is called [instruction](#scraping-instruction). The instruction is a guideline for extracting single piece of data from examined page, this piece of data will be the returned value.

We usually want to scrape more pieces of data from single examined page at once, and get them back to processing JavaScript code as a structured object with its properties set according to the scraping instructions. Therefore we need a way how to group the scraping instructions into higher logical [units](#scraping-unit), that allow us to specify the structure of the returned object. Due to the fact, that many pages nowadays use AJAX requests to fill in data in the page, we may need to wait for some element in the page to appear before we start executing the scraping instructions for given page. So part of the scraping unit is also an option for defining what to wait for and how long. The returned value of scraping routine is not a data object directly, but a promise. Finally, many times we find handy to use temporary variables for storing values, that we then re-use in scraping instructions many times, or based on which we branch scraping code. For performance reasons and for better code readability, we decided to make working with the temporary variables part of the scraping unit definitions.

Our programs and browser extensions often times need to support data-scraping from several pages. Therefore we need some way how to organise all the per-site scraping units into scraping [documents](#scraping-document). The scraping documents are mapping between supported sites / domains to scraping units (that define what to do on given site / page).

## Scraping instruction

Scraping instruction defines what sequence of operations needs to be performed in order to get the resulting output value. The sequence is encoded as an array. The first item of that array is either selector, command, or condition (that can be treated as special commands, too).

Selector is jQuery selector (i.e. a string) that specifies initial set of HTML elements, on which the subsequent commands will be executed.

Each command can take zero to many/unlimited number of arguments. The number, type, syntax and semantic of the arguments is left to be specified individually for each command. Among the arguments, we want to support results of nested instructions. The nested instructions are then encoded as nested array in the instruction sequence.

In order to ease reading of the syntax, we include support for command- (and condition-) chaining. Chain-able commands take implicit argument that is result of previous commands in the same chain. E.g. if first command takes two arguments and produces a result, then if in the definition array there are more than two arguments, the third argument is considered to be a new command, that takes the result of previous command as its first implicit input (and can of course have more explicit arguments, that will be taken from the array as usual). The chaining is, of course, not possible for functions that take unspecified number of input arguments (as there is no mean how to say what is the last argument of the command).

Each command should work on single value. When it happens that explicit or implicit input argument is an array, the operation will be performed on each item of the array individually  (i.e. all commands use implicit `forEach` loop).

Below is formal language definition of the scraping instruction:

    scrap-instr = <instr>             // scraping instruction is single instruction
    
    instr = '[' (<sel>|<cmd>) ']'     // instruction is an array with (processed) selector or with command
    
    sel = <sel-str> [ ',' <cmd> ]     // selector is a selector string (jQuery str),
                                      //   optionally followed with a comma and a chained command
    
    sel-str = string                  // selector string is a plain JavaScript string,
                                      //   interpreted as jQuery selector
    
    cmd = <cmd-name> [ ',' <cmd-tail> ]     // command is composed from a command name and optionally
                                            //   with arguments and/or chained command
    
    cmd-name = string                 // command name is a plain JavaScript string, used in lookup table

    cmd-tail = (
                 <args> |             // each command may have arguments (each command knows how many)
                 <cmd>  |             // in case it doesn't have args, it can still be followed
                                      //   with a chained command
                 <args> ',' <cmd>     // and even if it has (fixed-number of) arguments,
                                      //   it can still be followed with a chained command
               )
    
    args = <arg1> [ ',' <args> ]      // any number of command arguments, separated with commas

    arg1 = (                          // each command knows how many arguments it supports and what
                                      //   are their respective types.
                                      // supported types of command argument are:
             string |                 //   plain JavaScript string,
             number |                 //   integer or float,
             <instr>                  //   result of nested instruction chain
           )  

### Supported conditions

Conditions are special commands that return boolean value (`true` or `false`) and have fixed number of parameters. The conditions are used either in code branching, or for filtering (see [commands](#supported-commands)). Conditions are ***not*** chain-able commands!

#### Existence tests

Existence tests are: `exists`, `!exists`, `empty`, `!empty`. All of them take one `<arg1>` parameter.

Command `exists` returns `true` iff equivalent `(arg !== undefined && arg !== null)` JavaScript test returns `true`. Command `!exists` is the negation of the `exists` command.  

Command `empty` returns `true` iff equivalent `!!! TODO !!!` JavaScript test returns `true`. Command `!empty` is the negation of the `empty` command.

#### Comparisons

Comparisons tests are: `lt`, `le`, `gt`, `ge`, `eq`, `!eq`. All of them take two `<arg1>` parameters.

When the commands are evaluated to `true` (corresponding JavaScript tests):
* `lt`: `(arg1 < arg2)`,
* `le`: `(arg1 <= arg2)`,
* `gt`: `(arg1 > arg2)`,
* `ge`: `(arg1 >= arg2)`,
* `eq`: `(arg1 == arg2)`,
* `!eq`: `(arg1 != arg2)`

### Supported commands

#### 

## Scraping unit

## Scraping document