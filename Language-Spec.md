The text below is an attempt to take the original ideas from [here](https://github.com/salsita/Serrano/wiki/Scraping-meta-language) and turn them into more formal specification, based on which one can implement an interpreter of the language.

## Introduction

For syntax of the scraping metalanguage we decided to use JSON, because we'll write interpreter of the metalanguage in JavaScript, and with JSON we don't need to implement JSON parser. (Nested) objects, arrays, strings, numbers, ... all come for free as part of JSON notation / parser.

The smallest piece of scraping code in this document is called [scraping directive](#scraping-directive). The directive is a guideline for extracting single piece of data from examined page, this piece of data will be the returned value.

We usually want to scrape more pieces of data from single examined page at once, and get them back to processing JavaScript code as a structured object with its properties set according to the scraping directives. Therefore we need a way how to group the scraping directives into higher logical [scraping units](#scraping-unit), that allow us to specify the structure of the returned object. Due to the fact, that many pages nowadays use AJAX requests to fill in data in the page, we may need to wait for some element in the page to appear before we start executing the scraping directives for given page. So part of the scraping unit is also an option for defining what to wait for and how long. The returned value of scraping routine is not a data object directly, but a promise. Finally, many times we find handy to use temporary variables for storing values, that we then re-use in scraping directives many times, or based on which we branch the scraping code. For performance reasons and for better code readability, we decided to make working with the temporary variables part of the scraping unit definitions.

On any given page, we may want to scrape (at different times) different pieces of information. Also, we may want to alter the page in some ways (i.e. perform some action(s) on the page). We therefore need some means for grouping scraping units and actions related to the same page together. We do so in objects called [page rules](#page-rules).

Our programs and browser extensions often times need to support many different target pages. Thus we need one [global document](#global-document) that defines page rules mapping for each supported target page. The mapping is based on domain, URI regexp matching, or URI path.

## Scraping directive

Scraping directive defines what sequence of operations needs to be performed in order to get the resulting output value. The sequence is encoded as an array. It is either single command or selector (that is shortcut for command selecting specified elements from document DOM), or it is a sequence of more commands, selectors (we call this sequence an instruction then).

Selector is jQuery selector (i.e. a string) that specifies initial set of HTML elements, on which the subsequent commands will be executed. Plain selector starts with dollar sign `$`, we support also "decorated" selectors (starting with equal sign `=`, or tilde sign `~`) that are shortcuts for extra chained processing commands executed on initial result from selecting command. For more, see [selectors](#selectors).

Each command has its name (a string that starts with exclamation mark `!`) and can take zero to many (unspecified) number of arguments. The number, type, syntax and semantic of the arguments is left to be specified individually for each command. Among the arguments, we want to support results of nested commands, selectors, or instructions. The nested elements are then encoded as nested arrays.

In order to ease reading of the scraping directives, we include support for command and selector chaining into instructions. If the name of command or selector is prefixed with "greater than" sign `>`, it means that the interpreter will pass the return value of previous command / selector as the first parameter to this command / selector.  If there is no such returned value available, `undefined` will be passed as this implicit / chained argument. Selectors and commands may (and typically will) have more arguments, they then follow the selector / command name (regardless of the fact if we use implicit argument or not).

Each command should work on single value. When it happens that explicit or implicit input argument is an array-like object, the operation will be performed on each item of the array individually  (i.e. all commands use implicit `forEach` loop).  Unless we state explicitly otherwise, all the commands support implicit `forEach` looping.

Below is formal language definition of the scraping directive:

    // scraping directive is single selector or command or instruction
    scrap-directive = <sel> | <cmd> | <instr>
                                     
    // instruction is an array with (processed) selector / command,
    //   optionally followed with chained selectors / commands
    instr = '[' ( <sel> | <cmd> ) [ ',' <chained> ] ']'
    
    // selector is single-item array with selector name
    sel = '[' <sel-name> ']'
    
    // selector name is decorated jQuery selector string,
    //   optionally prefixed with '>' sign for argument chaining
    sel-name = ( '' | '>' ) + ( '$' | '~' | '=' ) + <string>
    
    // command is an array with command name,
    //   optionally followed with arguments
    cmd = '[' <cmd-name> [ ',' <args> ] ']'
    
    // command name is a plain JavaScript string (that starts
    //   with exclamation mark), used in command lookup table,
    //   it can also be prefixed with '>' sign for argument chaining
    cmd-name = ( '' | '>' ) + '!' + <string>
    
    // any number of command arguments, separated with commas
    args = <arg1> [ ',' <args> ]
    
    arg1 = (              // supported types of command argument are:
             <string> |   //   plain string,
             <number> |   //   integer or float,
             <object> |   //   nested object (e.g. "options" parameters),
             <array>  |   //   nested array (the interpreter must know
                          //     that the array argument should not be
                          //     treated as <cmd>, <sel>, or <instr>
                          //     types, i.e. evaluated)
             <sel>  |     //   nested selector (nested array, in fact)
             <cmd>  |     //   nested command (nested array)
             <instr>      //   nested instruction chain (also nested array)
           )
    
    // chained items are any number of comma separated selectors or commands
    chained = ( <sel> | <cmd> ) [ ',' <chained> ]


### Selectors

Selectors are special types of commands that don't have any arguments. Selector names start with either of the following: dollar sign `$`, equal sign `=`, or tilde sign `~`; the reminder of the string is treated as jQuery selector string.

In case it starts with dollar sign `$`, it is plain selector, that is used for collecting all elements from DOM that match that selector.  I.e. `$<sel>` is evaluated as request for selecting all the elements with that `<sel>` jQuery selector.  E.g. `$.myClass` will collect elements with `myClass` class.

For convenience we added two jQuery selector decorators (`=` and `~`) that allow short syntax fox commonly used (selector, command) instructions.

#### Decorator `=`

Selector that starts with equal sign, i.e. `[ "=selector" ]`, is treated as: `[ [ "$selector" ], [ ">!call", "text" ] ]`. That is selecting the specified element and invoking `text()` method on the jQuery result.

#### Decorator `~`

Selector that starts with tilde sign, i.e.  `[ "~selector" ]`, is treated as: `[ [ "$selector" ], [ ">!arr" ] ]`. That is converting the jQuery return object into true `array` object.

#### Selector augmentation

Selectors are also chain-able, in the way that the subsequent selectors filter down previous selections, i.e. augment the overall selector. Previous selectors must be plain selectors (i.e. starting with `$`, or `>$`), once you use any decorator (`=`, `~`, or chained variants `>=`, `>~`), further sub-selector won't work.

`[ [ "$.myClass" ], [ <cmd1> ], [ <cmd2> ], [ ">~li" ], ... ]` will first select all items matching first selector, then process them with commands `cmd1` and `cmd2` and then, on the resulting jQuery set, it will select `<li>` tags and converts them into array (that can be processed further). This also may be handy when filtering some entities based on their individual properties that are accessible by applying some sub-selector.

### Conditions

Conditions are special `<cmd>` commands that return boolean value (`true` or `false`). The conditions are used on their own (as commands returning `true` or `false`, or as arguments either in code branching, or in filtering (see [commands](#supported-commands)). In code branching the condition is fully evaluated before the interpreter decides which code branch to use (see `!if` command), for filtering the condition is evaluated as part of the filtering process on each filtered item (i.e. not in advance).

#### Existence tests

Existence tests are: `!exists`, `!nexists`, `!empty`, `!nempty`. All of them take one `<arg1>` parameter.

Test `!exists` returns `true` iff equivalent `(arg !== undefined && arg !== null)` JavaScript test returns `true`. Command `!nexists` is the negation of the `!exists` condition. Note that we work with jQuery selectors here, so until you select specific item from the array jQuery returns, you'll probably need to use `!nempty` test for checking if jQuery found the desired item or not.

Test `!empty` returns `true` iff equivalent `('object' === typeof(arg)) && (('length' in arg) ? (0 === arg.length) : (0 === Object.keys(arg).length))` JavaScript test returns `true`. Condition `!nempty` is the negation of the `!empty` condition.

#### Comparisons

Comparisons tests are: `!lt`, `!le`, `!gt`, `!ge`, `!eq`, `!neq`. All of them take two `<arg1>` parameters.

When the commands are evaluated to `true` (corresponding JavaScript tests):
* `!lt`: `(arg1 < arg2)`,
* `!le`: `(arg1 <= arg2)`,
* `!gt`: `(arg1 > arg2)`,
* `!ge`: `(arg1 >= arg2)`,
* `!eq`: `(arg1 == arg2)`,
* `!neq`: `(arg1 != arg2)`

#### Compound conditions

You can combine any number of existence conditions and comparison tests using `!and`, `!or`, `!all` or `!any` operators. Commands `!and` and `!all` are interchangeable, and so are `!or` and `!any`. All of them take any number of `<arg1>` parameters.

Operator `!and` (`!all`) has the same behavior as Javascript `&&` operator, `!or` (`!any`) is equivalent to `||`. Operator `!or` (`!any`) on *arg1*, *arg2*, ..., *argN* returns the same value as corresponding JavaScript `(arg1 || arg2 || ... || argN)` would, while operator `!and` (`!all`) returns the same as `(arg1 && arg2 && ... && argN)` JavaScript test would  return.

**Examples:**

    // checks if there is some element with `myClass` class
    [ "!nempty", [ "$.myClass" ] ]
    // ... the same, using parameter chaining
    [ [ "$.myClass" ], [ ">!nempty" ] ]
    
    // (0 < 1)
    [ "!lt", 0, 1 ]
    
    // ((0 < 1) && (3 > 2))
    [ "!and", [ "!lt", 0, 1 ], [ "!gt", 3, 2 ] ]
    
    // (( ... ) || ("hello" !== "world"))
    [ "!or", [ [ "$.myClass" ], [ ">!nempty" ] ], [ "!neq", "hello", "world" ] ]
    
    // ((1 < 0) || (2 < 1) || (3 < 4))
    [ "!any", [ "!lt", 1, 0 ], [ "!lt", 2, 1 ], [ "!lt", 3, 4 ] ]
    
    // ((1 < 0) && (2 < 1) && (3 < 4))
    [ "!all", [ "!lt", 1, 0 ], [ "!lt", 2, 1 ], [ "!lt", 3, 4 ] ]

### Supported commands

As already mentioned above in the introduction, all commands (and selectors, for that matter) can be chained, in terms of passing return value of previous command as first input argument of next command. To do so, just prefix the command name with "greater than" sign `>`. That means that if the command takes *n* arguments, then the first one will be supplied in form of return value of previous command. The number of arguments that follow the command name is reduced by *1* to *n-1*.

If the command is expected to work on a basic type (e.g. simple string), but an array-like object is provided as input parameter (e.g. using command chaining described above), the operation will be applied to all elements of that array individually, using `forEach` approach implicitly. The return value will then also be array-like object.

#### Setting and getting temporary values

There are two commands for working with temporary variables: `!setVal` and `!getVal`. For these commands the implicit `forEach` looping rule is ***not*** applied.

Command `!setVal` takes one `<arg1>` argument and one `<string>` argument, stores the value of the first argument under name provided by the second argument. If the name was already used (i.e. temporary variable with that name already exists), its value is updated with the new value. Returning value of `!setVal` command is the stored value, that can be used for following chained command.

Command `!getVal` returns value previously stored with `!setVal`. Command `!getVal` takes one `<string>` parameter, it is the name of the variable, value of which we want to get. If there is no such variable available, the return value is `undefined`.

**Examples:**

    // single command that stores value 0 under name "zero",
    //   the returned value of this command is 0,
    //   there can be chained command using this returned value further
    [ "!setVal", 0, "zero" ]
    
    // instruction that calculates some value and then invoking
    //   setVal command to store it under name "val";
    //   again, this command may be followed with another chained command(s)
    [ ..., [ ">!setVal", "val" ], ... ]
    
    // instruction starting with command getting the value of previously stored
    //   variable "val", possibly followed with another chained command(s)
    [ [ "!getVal", "val" ], ... ]

#### Converting objects into true array

When jQuery selector is used for selecting some objects from DOM, the returned value is array-like object that has some methods defined. Often times we want to process the returned objects in true `array` fashion. For this purpose, we have `!arr` command that takes one `<arg1>` argument which is converted it into true JavaScript `array` type.

The `!arr` command supports not only converting jQuery array-like objects, you can use it also for converting single values into `array` with one item in it: the argument you passed to the `!arr` command.

To sum up: when used on jQuery return object, or any other array-like object, the command converts it into true `array`. When used on single values, it creates `array` with that argument as the only item of the created array. Warning: plain `string` is also array-like object!

**Examples:**

    // converts jQuery return object into true array object
    [ [ "$li .age" ], [ ">!arr" ], ... ]
    // selector decorator for the same
    [ [ "~li .age" ], ... ]
    
    // returns array [ 1 ]
    [ "!arr", 1 ]

#### Accessing object properties

Note: for commands defined in this section, the automatic `forEach` loop rule does ***not*** apply, these commands control on their own differences between simple types and array-like types.

Command `!prop` is used for accessing object property of given name. The command takes two arguments: first one defines on which (set of) object(s) we'll be selecting the property from; second argument is of plain `<string>` type and defines the property name. The evaluation logic is as follows:

1. If provided object has specified property, the value of that property (of the passed object) is returned.
2. If not, and the passed object is array-like, the property lookup will take place on the array items.
3. `undefined` is returned when the property doesn't exist on examined object.

Sometimes it can happen that the property we want to access on array-like object exists on the main object as well as on all its elements (e.g. the `length` property on array of strings). In case we prefer inspecting the property on inner elements, it is sufficient to pass one more ***truthy*** extra argument. This extra argument changes the invocation rule of the `!prop` command so that it skips checking of the property on the passed object (i.e. step #1 above) and starts iterating it right away.

**Examples:**

    // command extracting "innerHTML" property
    //   from all objects with "myClass" class
    [ "!prop", [ "$.myClass" ], "innerHTML" ]
    // ... the same, parameter chaining
    [ [ "$.myClass" ], [ ">!prop", "innerHTML" ] ]
    
    // collecting the lengths of the names,
    //   i.e. NOT asking for number of collected names
    [ [ "~names" ], [ ">!prop", "length", "inner" ] ]

#### Invoking object methods

Note: for commands defined in this section, the automatic `forEach` loop rule does ***not*** apply, this commands control on their own differences between simple types and array-like types.

Similar to accessing object properties, we want to be able to invoke arbitrary methods on provided (set of) object(s). When working with jQuery object sets, many functions one can invoke on the objects don't take any input arguments. On the other hand, we want to be able to invoke functions that do have arguments. For this reason, we have two commands here: `!call` simply invokes method with provided name (with no arguments), while `!apply` take extra `<array>` argument that holds the method input arguments.

The `!call` command takes two arguments: the first one is object (simple or array-like) defining where to invoke the method, the second `<string>` argument defining the name of the method to be invoked there. The evaluation logic is as follows:

1. If provided object has specified method, the method will be invoked on the passed object.
2. If not, and the passed object is array-like, the method will be invoked on each item of that object.
3. If the method doesn't exist on the passed object, and the passed object is not array-like object, the operation will fail.

The `!apply` command has one more argument compared to `!call`. Its type is `<array>` (that is ***not*** evaluated as `<instr>` type) and items of this array are all passed as input arguments to the invoked method. The `!call` command is in fact the same as `!apply` with extra argument set to empty array `[]`. The `!apply` command follows the same invocation logic as the `!call` command.

Sometimes it can happen that the method we want to invoke on array-like object exists on the main object as well as on all its elements (e.g. the `toString` method). In case we prefer invoking the method on inner elements, it is sufficient to pass one more ***truthy*** extra argument (accepted both by `!call` and `!apply` commands). This extra argument changes the invocation rule of the commands so that they don't attempt to invoke the method on the passed object, but start invoking it directly on the inner elements.

**Examples:**

    // invoking toString() on jQuery result object
    [ "!call", [ "$.myClass" ], "toString" ]
    // ... the same
    [ [ "$.myClass" ], [ ">!call", "toString" ] ]
    
    // invoking toString on all elements in jQuery result object    
    [ "!call", [ "$.myClass" ], "toString", "inner" ]
    
    // assuming we have an array of strings from previous operation,
    //   here invoking (on each string) substr() method,
    //   passing 1 as the only input argument to substr() method
    [ ..., [ ">!apply", "substr", [ 1 ] ] ]      
    
    // enforcing invocation of substr() method on inner elements
    [ ..., [ ">!apply", "substr", [ 1 ], "inner" ] ]

Sometimes, when passing the array argument to `!apply` (or to any command that takes array argument), we need to pass array that we interpret first (resulting still in an array that we'll to `!apply`). For this purpose we introduced `!interpretArray` command. It takes an array of *commands*, which it interprets and returns array of respective results.

**Example:**

    [ ['!constant', 'aba'], ['>!apply', 'replace',
        ['!interpretArray', [ ['!regexp', 'a','g'], ['!constant', 'b'] ]] ]]
    // ---> 'bbb'

#### Code branching

For code branching we use `!if` command, that has two or three arguments. The first argument is [condition](#conditions), that is resolved and its return value determines what is the returning value of the whole `!if` command. In case the the condition is resolved to `true`, the returning value is the value of the second argument (of `<arg1>` type). In case the condition is resolved to `false` value, the returning value of the whole `!if` is the third argument (also of `<arg1>` type) if this argument is provided, or `undefined` otherwise.

**Examples:**

    // returns the string if the item exists,
    //   the result is `undefined` otherwise
    [ "!if", [ [ "$.myClass" ], [ ">!exists" ] ], "The item exists!" ]
    
    // returns one of the two strings
    [ "!if", [ "!exists", [ "$.myClass" ] ],
      "The item exists!", "Oh no, it does not exist." ]

#### RegExp support

For working with regular expression, we need to be able first to create a `RegExp` object. For that we use `!regexp` command that takes two strings: the first (mandatory) string describes the pattern, the second (optional) describes the flags.

Now we can use `!match` command to match any given string against our `RegExp` object. It returns either `null` when there is no match, or an array of matched string elements.

**Example:**

    [ ['!constant', 'For more information, see Chapter 3.4.5.1'], ['>!match', ['!regexp', '(chapter \\d+(\\.\\d)*)', 'i']] ]

#### Date support

We decided to add support for JS Date format, so that you can create Date objects and create / use / modify them in the Serrano rules directly. The `!date` command takes either no parameter (in which case the returning value is equivalent of JS code `new Date()`, or it takes one argument `arg`, in which case the command returns equivalent of JS code `new Date(arg)`.

**Examples:**

    ['!date']                     // no argument
    ['!date', 1234567890123 ]     // number of ms since Epoch
    ['!date', '2014-09-09' ]      // parsing the string argument


#### Filtering

Filtering is a means for reducing array of results to only items that pass some filtering criterion. For this purpose we define `!filter` command that takes the array-like `<arg1>` argument and on each item of the array it evaluates ***partial*** [condition](#conditions) that comes as the second argument to `!filter` command.

By ***partial*** condition we mean the that the condition that is argument of the `!filter` command should use argument chaining, i.e. should be evaluated on each tested item of the filtered object / array.

**Examples:**

    // will pass only items with age set to 18 and more
    [ "!filter", [ "~li .age" ], [ ">!ge", 18 ] ]
    // ... the same, just different syntax
    [ [ "~li .age" ], [ ">!filter", [ ">!ge", 18 ] ] ]

While the above example would work, more frequent use-case of filtering is that you need to filter some items of array-like object (chosen with jQuery selector), based on some ***properties*** of the items in the array. For this, we can leverage the fact that the items passed to `!filter` are jQuery object, i.e. we can access the property we need using selector chaining.

**Example:**

    // will pass PERSONS whose AGE is 18 and more
    [ "!filter", [ "$.person" ], [ ">=.age", ">!ge", 18 ] ]

However, this still may not be sufficient in cases where you want to filter items based on some totally unrelated criterion. For that purpose we introduce one more command that will help in these (hopefully rare) cases: `!indices`. It has the same signature as the `!filter` command, but this time, it does not return array of items that pass the filtering criterion, but instead it returns array of ***indices*** of the items that passed the criterion. This array, when used as argument to `!at` command, can select items from ***different*** array, but from the same indices.

What it is good for? Imagine you have list of (name/age) pairs on your page. The name/age information is stored separately on the page, so you cannot leverage the condition sub-selectors technique. You want to scrape the names of persons whose age was 18 already. Assume you scraped two independent arrays: `names` and `ages` (the items of which are corresponding to each other: n-th values from the arrays talk about the same person). Now using `!indices` command you get indices of items in `ages` array that are greater than or equal to 18. Using this indices array, you `!at` corresponding names from the `names` array, as you were interested in names.

**Example:**

    // see the text above for explanation of this example ...
    [
      "!at", 
      [ "!getVal", "names" ], 
      [ "!indices", [ "!getVal", "ages" ], [ ">!ge", 18 ] ]
    ]

Again, assuming the `names` and `ages` were selectable properties of some common entity (e.g. persons), we can use also selector augmenting as shown above to achieve the same:

    [
      [ "$.persons" ],
      [ "!filter", [ [ ">=.age" ], [ ">!ge", 18 ] ] ],
      [ ">$.name" ]
    ]

#### Array reduction

Often times we don't want to know each individual item of the resulting array, but the number of items in the array. For this purpose, we introduced command `!len`, which returns either the number of items in array, or the number of own enumerable properties for objects.

**Examples:**

    // returns number of <li> items with "name" class found
    [ "!len", [ "~li .name" ] ]
    // ... the same
    [ [ "~li .name" ], [ ">!len" ] ]

Sometimes we are interested only in certain item(s) from the returned array. If we know the index (indices) of the item(s) (or we are able to calculate it/them), we can use the `!at` command that is equivalent to `[]` array operator in JavaScript with the difference that we support multiple and negative indices. Positive indices (starting with 0 for the first item) count the items from the beginning of the array, while negative count them backwards from the end of the array (starting with -1 for the last item). If the argument is single numeric value, the item (value) at provided index is returned, if the argument is array, the returned value is also array with items picked from provided indices (i.e. the `!at` command does ***not*** use implicit `forEach` looping).

**Examples:**

    // the second item from the array returned by the selector
    [ "!at", [ "~li .name" ],  1 ]
    
    // last but one item from the returned array
    [ [ "~li .name" ], [ ">!at", -2 ] ]
    
    // returns array of names whose indices are taken from
    //   different array using !indices command
    [
      "!at",
      [ "~li .name" ],
      [ [ "~li .age" ], [ ">!indices", [ ">!ge", 18 ] ] ]
    ]
                                      
There are two convenience commands for accessing first and last items in the arrays: `!first` and `!last`.

**Examples:**

    // first item, shortcut for [ "!at", [ "~li .name" ], 0 ]
    [ "!first", [ "~li .name" ] ]
    
    // last item,  shortcut for [ "~li .name", [ ">!at", -1 ] ]
    [ "~li .name", ">!last" ]

#### Arithmetics

There are four basic arithmetic operations (commands) supported in our scraping language: `!+`, `!-`, `!*`, and `!/`. All of them take two arguments. Each of them is either a number, or an array of numbers.

If both the arguments are plain numbers, the result is also number, representing the result of the operation. If left argument is an array-like object and right argument is a number, the result is array holding results of the operation applied on each item of the left array and the single number as the right argument. The same logic is applied if left argument a number and right argument is an array-like object: the result is array holding results of the operation applied on the single number and on each item of the right array sequentially. If both the arguments are array-like objects, and are of the same lengths, the operations is sequentially applied on corresponding pairs of the items from the arrays. If the arrays are ***not*** of the same lengths, the result is `NaN`. The `NaN` value will be also returned each time any of the (inner) arithmetic operation is applied on non-numeric arguments.

**Examples:**

    // scalars
    
    [ "!+", 3, 5 ]     // 8
    [ "!-", 3, 5 ]     // -2
    [ "!*", 3, 5 ]     // 15
    [ "!/", 3, 5 ]     // 0.6
    
    // array + scalar
    
    // assume "data" holds array [ 1, -1, 2, 5, 3, 7 ]
    
    [ "!+", [ "!getVal", "data" ], 5 ]   // [ 6, 4, 7, 10, 8, 12 ]
    [ "!*", [ "!getVal", "data" ], 5 ]   // [ 5, -5, 10, 25, 15, 35 ]
    
    [ "!-", 5, [ "!getVal", "data" ] ]   // [ 4, 6, 3, 0, 2, -2 ]
    [ "!/", 5, [ "!getVal", "data" ] ]   // [ 5, -5, 2.5, 1, 1.6667, 0.7143 ]
    
    // array + array
    
    [ "!*", [ "!getVal", "data" ], [ "!getVal", "data" ] ]    // [ 1, 1, 4, 25, 9, 49 ]
    [ "!/", [ "!getVal", "data" ], [ "!getVal", "data" ] ]    // [ 1, 1, 1, 1, 1, 1 ]

    // assume "tmp" holds array [ 0, 1 ]

    [ "!+", [ "!getVal", "data" ], [ "!getVal", "tmp" ] ]     // NaN

Command `!sum` reduces numeric array-like object into single numeric scalar. It simply iterates through the array and sums up all the items.

**Examples:**

    // assume "data" holds array [ 1, -1, 2, 5, 3, 7 ]
    
    [ "!sum", [ "!getVal", "data" ] ]        // 17
    [ [ "!getVal", "data" ], [ ">!sum" ] ]    // same, just different syntax
    
    // used for calculating average
    
    [
      "!/",
      [ "!sum", [ "!getVal", "data" ] ],
      [ "!len", [ "!getVal", "data" ] ]
    ]    // 2.8333

Command `!avg` reduces numeric array-like object into single numeric scalar representing the average value of the items from the array. It is added only for convenience, the average could have been calculated even without this extra command, as illustrated in the example above.

**Examples:**

    // assume "data" holds array [ 1, -1, 2, 5, 3, 7 ]
    [ "!avg", [ "!getVal", "data" ] ]    // 2.8333
    
    // filtering above-the-average values
    [
      [                // storing the average
        "!setVal",
        [ "!avg", [ "!getVal", "data" ] ],
        "avg"
      ],
      [ "!getVal", "data" ],
      [
        ">!filter",  // filtering passed data
        [ ">!gt", [ "!getVal", "avg" ] ]
      ]
    ]  // returns: [ 5, 3, 7 ]

#### DOM manipulation

For scraping purposes, one usually doesn't need to modify the DOM, we typically want to collect some information from the page. But we'll be using commands also to implement Actions, which change the page (e.g. add some elements to the page, change styles, remove elements, ...). For this purpose we introduce the following commands: `!insert`, `!remove`, `!replaceWith`.

`!insert` takes 3 arguments: `$` selector (must be interpreted already) defining where we'll be inserting to, position of inserted element relative to the selector (string: `before` or `after`), and finally HTML string with inserted content.

This third argument may be a template string, where variables are enclosed in `{{` and `}}` braces. Names of interpreted variables are either plain names, or refer to nested properties using standard JS dot notation.

The variables are interpreted using `context.template` property of the engine at run-time (see Serrano public API documentation). It is expected to be an object holding all the key-values pair we need to interpret in the template. In case a variable is not found there, it can be logged by the library (for logging capabilities, please also see the public API documentation).

**Examples:**

    [ '!insert', [ '$p:first' ], 'before', '<h2>Hello John!</h2>' ]
    [ '!insert', [ '$p:first' ], 'before', '<h2>Hello {{person.name}}!</h2>' ]

Command `!remove` deletes selected element from the DOM. It takes one argument only: interpreted `$` selector holding the element(s) to be removed.

**Examples:**

    [ '!remove', [ '$p:first' ] ]

Finally, command `!replaceWith` is used for replacing selected element(s) with new content (specified with HTML string / template string). It takes two arguments: interpreted `$` selector and HTML definition of new content.

**Examples:**

    [ '!replaceWith', [ '$h1:first' ], '<h1>My new heading</h1>' ]
    [ '!replaceWith', [ '$p:last' ], '<p>Bye, {{name}}. See you soon.</p>' ]

#### For more convenience

In the sections above we already listed several commands (`!any`, `!all`, `!call`, `!len`, `!first`, `!last`, `!avg`) that we added for shorter syntax and more convenient usage of the scraping language. In this section we add a few more commands, the functionality of which would be accessible using `!call` or `!apply` commands on `Array` or `String` underlaying objects. But since we expect the usage of the commands defined here rather frequent, we make them (explicit) part of the language.

There is also one important difference between the convenience form and its `!apply` equivalent you should be aware of: while you can provide only array of literals (non-interpreted values) to `!apply`, you can provide `<arg1>` values to their convenience equivalents, which gives them a little more power (you can "calculate" the passed arguments).

Command `!constant` takes one argument and the result of the command is the value of the passed argument uninterpreted. Since we are using type-checks for deciding how to interpret arguments, this command is useful especially for passing arrays as values, without the engine interpreting them. Example: `[ [ "!constant", [ "a", "b" ] ], [ ">!len" ] ]`. 

Command `!concat` takes any number of array-like objects and turn them into single array holding all the argument arrays merged together. Example: `[ "!concat", [ "~.group1" ], [ "~.group2" ], [ "~.group3" ] ]`.

Command `!union` has very similar behavior to `!concat`, the only difference is that it removes duplicate items from the resulting array.

Command `!splice` removes items from provided `<array>`. The underlaying JavaScript `splice` modifies the array in place and returns the removed items.  This is something we do ***not*** do.  We return the modified array instead. Besides the array to be processed, the `!splice` command takes two numerical arguments: `index`, and `howmany`. Negative `index` value means the index is calculated from the end of the array backwards (with `-1` for the last item). `[ "!splice", [ "!getVal", "arr" ], index, howmany ]` returns the array `arr` after JavaScript code `arr.splice(index, howmany)` is executed.

Command `!join` turns array-like object into single string. It takes array-like object `arr` and a `string` separator `sep`. `[ "!join", arr, sep ]` is equivalent to `[ "!apply", arr, "join", [ sep ] ]`.

Command `!lower` converts provided string `str` to lower case. `[ "!lower", str ]` is equivalent to `[ "!call", str, "toLowerCase" ]`.

Command `!upper` converts provided string `str` to upper case. `[ "!upper", str ]` is equivalent to `[ "!call", str, "toUpperCase" ]`.

Command `!trim` trims provided string `str`. `[ "!trim", str ]` is equivalent to `[ "!call", str, "trim" ]`.

Command `!split` splits provided string `str` into string parts based on provided string separator `sep`. `[ "!split", str, sep ]` is equivalent `[ "!apply", str, "split", [ sep ] ]`.

Command `!substr` extracts substring from provided string `str`. It takes (numeric) argument `start` and optionally second (numeric) argument `length`. `[ "!substr", str, start ]` is equivalent to `[ "!apply", str, "substr", [ start ] ]`. `[ "!substr", str, start, length ]` is equivalent to `[ "!apply", str, "substr", [ start, length ] ]`.

Command `!replace` searches a string `str` for a specified string value `searchval`, and returns a new string where the first occurrence of `searchval` is replaced with provided `newval` string values. `[ "!replace", str, searchval, newval ]` is equivalent to `[ "!apply", str, "replace", [ searchval, newval ] ]`. Similarly command `replaceAll` (which takes the same arguments as `!replace`) searches provided string and there replaces *all* occurrences of searched value with new value.

We also want to be able to exercise some browser-tab related objects, to be able to get more information from there, which we could use for calculating / deriving more values that we can use in our rules. The objects we decided to make available this way are:

* main `window`: using command `!window`,
* `window.document`: command `!document`, and
* `window.document.location.href`: accessible using command `!href`

Since using jQuery `attr` function seemed to be quite heavy in our rules, we added support for it into Serrano language directly, too. That is, `!attr` takes two parameters: first is object (typically evaluated jQuery selector) on which we invoke `attr` function (this function should exist there!) and we pass second argument (to our `!attr` call) as the only parameter to the invoked `attr` function.  I.e. `[['$sth'], ['>!attr', 'foo']]` is equivalent to the JS/jQuery code `$('sth').attr('foo')`.


## Scraping unit

Now, when the scraping directive is well defined, we want to group multiple scraping directives into higher-level units, that define what to scrape on given examined page, and return structured JavaScript object back to invoking code.

Many pages today use AJAX requests to fill in data in the page, we may need to wait for some element in the page to appear before we start executing the scraping directives for given page. So part of the scraping unit is also an option for defining what to wait for and how long. This asynchronous aspect of the page processing implies that the returned value of scraping routine is not data object directly, but a promise.

When we are ready to scrape the page, it is often necessary to perform some actions on the page (fill in some text fields, click some buttons, ...) to manipulate the page to show the data we are interested in. For this purpose, we have optional Actions part of the scraping unit, that allows performing these actions. Since we use jQuery in scraping directives already, it is sufficient to use scraping directives (selector + invoking method on jQuery result) to perform the actions. So the Actions part of the unit is not about new semantics, but rather about execution order.

By invoking `!setVal` and `!getVal` commands, one can set and get temporary variables from scraping directives as needed. Sometimes we know list of variables (and their respective definitions) that we'll be referencing form "main" scraping directives in advance, and can describe them in dedicated Temp section of the scraping unit. Again, this is not about new semantics (we use scraping directives as usual), it is merely about execution order.

In the end, we'd like to return result. If it is single value, we may want to return it directly, otherwise we want to return object with specified properties holding references to scraping results.

To wrap up:

1. the return value of processing the scraping unit is a promise
2. the execution order is: `waitFor`, `actions`, `temp`, `result`
3. the only mandatory section is the `result` section

Below is formal language definition of the scraping unit:

    // scraping unit is a structured object with 3 optional and 1 required properties:
    scrap-unit = {

      // OPTIONAL, wait-actions loop.
      // Array with wait instructions and actions definitions, executed in provided
      // order. All the wait instructions are BLOCKING, i.e. the execution stops
      // until the element is accessible. If the element is still missing after
      // defined time period, the whole execution of this scraping unit quits.
      // IMPORTANT: if "waitActionLoop" property is defined, "wait" and "actions"
      //   properties are IGNORED! (i.e. "waitActionLoop" takes precedence)
      // <wait> ... see below for the type of "wait" property,
      // <actions> ...  ---> "actions" property
      waitActionsLoop: [ ( <wait> | <actions> ), ... ],      
      
      // OPTIONAL, how long (`millis`) to wait for element (`name`) to appear
      // if it doesn't appear, the promise is rejected
      wait: {
        name: <string: jQuery selector>,     // required
        millis: <int: milliseconds to wait>  // optional, default: 2000, 0 means forever
      },
    
      // OPTIONAL, array of <scrap-directive>s, executed in specified order,
      // execution of the actions starts AFTER `waitFor` condition is met
      // (if specified), otherwise it starts as the first execution step
      actions: [
        <instr>,
        <instr>,
        ...
      ],
      
      // OPTIONAL, dictionary of temporary variables, the variables can be
      // inter-dependent, i.e. using the `prio` property one can define
      // the execution order; each `temp` property defines a variable in
      // the same fashion as command [ "!setVal", <code>, "name" ] would.
      temp: {
        <name:string>: <scrap-directive>
        <name:string>: <scrap-directive>,
        ...
      },
      
      // REQUIRED, the resulting value / (nested) object
      // holding the scraped values
      result: <result-type>   // see below for <result-type>
      
    }
  
    // either scraping directive directly, or (nested) object with properties
    // holding the scraping results; the depth of the `result` object is limited
    result-type = <scrap-directive> || {
      <name:string>: <result-type>,
      <name:string>: <result-type>,
      ...      
    }


## Page rules

For each supported target page, we may need several scraping units (for scraping various sets of information pieces), or one or more actions for manipulating the page. Various (8) combinations of what can be configured for the page are possible: we can have 0 / 1 / many scraping units available for the page, and also we can have 0 / 1 / many actions available. The only combination to rule out is 0 units + 0 actions.

When talking about actions, we should describe better what these are for us: by actions we mean scraping directives that use DOM manipulating commands.

So having scraping units and actions in place, we can bundle them together and create an object holding all we need for a given URI. We call it _pageRules_ object and it has the following format:

    page-rules = {
        scraping: <unit-or-object>,   // optional, either missing, or single unit, or named units
        actions: <action-or-object>,  // also optional: missing / single action / named actions
        // you can store any custom fields / data here, according to your app needs
    };

    // for scraping unit(s)
    unit-or-object = <scrap-unit> || {
        <scrap_name:string>: <scrap-unit>, 
        <scrap_name:string>: <scrap-unit>,
        ...
    }
    
    // for action(s)
    action-or-object = <scrap-directive> || {
        <act_name:string>: <scrap-directive>,
        <act_name:string>: <scrap-directive>,
        ...
    }

The anticipated usage is the following:

    var rules = serrano.document.getRules(uri);  // obtaining pageRules object
    serrano.engine.setRules(rules);              // ... to be used by the engine (in the page)
    
    // scraping part  (when rules.scraping is defined)
    // (A) scraping is a scraping unit
    serrano.engine.scrape().then(function(result)) { /* use the result here */ });
    // (B) it is a complex object (scr_name is the key in the object)
    serrano.engine.scrape(scr_name).then(function(result)) { /* ... */ });
    
    // actions part  (when rules.actions is defined)
    // (A) actions is a scraping directive
    serrano.engine.exec(<template-context>);  // template-context is optional
    // (B) it is a complex object (act_name is the key in that object)
    serrano.engine.exec(act_name, <template-context>);  // again, the context is optional


## Global document

Now we have described all the building blocks and reached the very top of the hierarchy. The only remaining problem to be solved here is to introduce some structure that specifies what page rules are associated to what URIs.

The individual association is described using a _document item_. Array of _document items_ form the top-level _global document_:

    // Global document is the most top-level structure and consists of document items
    global-document = [
        <document-item>,
        <document-item>,
        ...
    ]

Each _document item_ defines URI requirements that must be met by the actual (tested) URI to be associated with the rules object. If multiple items in the document match the URI, the item with the highest priority is selected.

### Document item

The document item is an object with four possible properties:
* _domain_ is the first (and mandatory) property,
* _regexp_ or _path_ (both optional) properties are used for further URI filtering,
* _rules_ is the value (object) returned upon URI match (mandatory property, too).

The definition is then as follows:

    document-item = { 
        // (mandatory) domain, must *not* have the trailing slash,
        // i.e. 'google.com' is correct, 'google.com/' is not
        domain: <string>,
    
        // (optional) regexp, used for matching the URI, higher prio than path
        regexp: <string>,
    
        // (optional) path, used for matching URN, must have leading slash, 
        // i.e. "/" and "/company" are valid paths, whereas "company" is not
        path: <string>,
    
        // (mandatory) rules, resulting rules object
        rules: <page-rules>
    }

### Default item

Default item is any item that has the _domain_ attribute value set to `*`. This item matches all URIs, and has the lowest priority. 

### Document item priority

First criterion is the "length" of a domain. The length is defined as a number of delimiting dots (.) in the domain string. E.g. length of `*` is 0, length of `google.com` is 1 and the length of `maps.google.com` is 2. Higher length implies higher priority.

The next criterion for priority is determined by other fields. The _regexp_ field has higher priority than the _path_ field. Both fields are optional and they cannot be used at once.