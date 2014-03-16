# Goals & philosophy
The Serrano Scraping Language (SSL) is a domain specific language designed to be **lightweight** (meaning easy to write in and hopefully also easy to compile), **concise**(easy tasks should require little code), yet powerful enough to parse and preprocess data from **most** websites without any external JS. 
The main goal in mind it to make a language that would be easier to use than javascript for scraping and preprocessing.
 Another goal was to make it **in-place** and **"non-procedural"-like**, i.e. that the instructions are written in a structure that itself suggests the format of the output. The goal is **not** to design a robust touring-complete language with hundreds of features and capabilities similar to programming languages but an easy-to-use language that can deal with most common problems in a nice way.
 
# Language structure & features
Programs in SSL will be written in JSON (to be easy to process&compile) and compiled into javascript by javascript.

## Basic features
There is a number of things such language must be able to handle to be usable at least at the basic level.
These things include:
### Data extraction from DOM 
One of the most important operations this language needs to do is data extraction from web.
In SSL, we decided to use  jQuery under the hood, so we have full CSS selector support + some additional selectors added by jQuery. Using advanced capabilities of jQuery selectors is **strongly** encouraged even though some operations could be done using simple jQuery selectors + additional preprocessing.

### Function chaining 
Chaining keeps the code short and easy to read, so we believe this should be one of the core features, especially since we don't want to use assignment operator when not needed.

### Small subset of basic functions
The emphasis is on the word **basic**. These functions are **not** necessarily equivalents to javascript functions with the same name. Functions such as `!ajaxget`/`!ajaxpost` can **not** get a function as an input parameter, etc.

 Basic text processing: `!concat`, `!lowercase`, `!uppercase`,`!capitalize`, `!replace`, `!match`, `length`,...
 
 Basic typecasting: `!toString`, `!toInt`, `!toArray`,...

 Basic ajaxwork: `!ajaxget`, `!ajaxpost`, ...

 Basic arithmetic operations like `+`, `-`, `*`, `/`.

 Array operations: `!getAt`, `!merge`, `!union`(set operation. merges&removes duplicities)

### Built-in `each()` (implicit iteration)
The language should be able to distinguish whether is a chaining function called on a simple object or an array of objects and behave accordingly (when called on an array, call `each()` in the background)

## Advanced features
Sometimes we need to make more complex data manipulation, so these features should help it.

### Simple conditions
There are only a few: <=, <, ===, !==, empty and nonEmpty.
We can call them `!le`, `!lt`, `!eq`, `!neq`, `!empty` and `!nempty`, respectively.
 
### Simple if-else branches
Without the explicit elseif statement. Takes a condition and branches.
  
### `!filter()`
Takes a condition. Returns a filtered array.

### Simple arithmetics
Operations like additions, extraction, multiplication and division supported.

### "Assignment" operator
We want to minimize the use of an assignment operator.
However, in more robusts scripts, the code without some assignment operator would be very painful to read and write, so we allow to assign values to properties of the structure via functions `getVal`, `setVal` and `delVal`.

### Nested structure
Although using flat structure is encouraged (for simplicity reasons), one may still need multidimensional objects, so they are supported.

#Drawbacks 
SSL has several drawbacks than are important to consider.
First, since the language is designed mainly for scraping, and **simple** text processing, is may be quite hard to do some complex stuff with it. Including: parsing date and time from all the formats.
And example of a site where parsing is (almost) impossible without custom external javascript functions is Facebook. 

Also, because SSL is non-procedural-like, there is no **explicit** for and while loop (but still, they can be used implicitly when chaining) and there is no recursion which cuts down on the expressive power of the language. But since this is quite an uncommon operation, we believe this won't make SSL less applicable.

Plus, there is no custom function definition which further means no recursion and no need for functions like `map()` and `reduce()`.

On the top of that, polish notation is used and that may be little hard to read/write.

# Dealing with the drawbacks
There are several ways of dealing with them. 
The first one is to extend the architecture of the SSL and add some other features, such as custom function definition, and extend the basic set of functions (add those that are really hard to write in SSL). Hard-wiring functions makes the language less flexible, but makes it more expressive. Nevertheless, in some cases this is almost sure to happen since we have some serious problems with parsing date&time.

Second way is to extend the design of the language. For example add support custom functions()
 However, in that case the language would be more robust and harder to implement. In any case,
I wrote a demo in the Quick examples for custom function syntax.

Another way is to rethink the design from the ground and make it more expressive by default.
One of the ways to do this to use coffeescriptish syntax instead of JSON and then to "compile it". The problem of this approach is that it can be harder to implement and would make the SSL somewhat less lightweight.


#Syntax:
Below is a description of how a language is supposed to look like.

## Quick examples & ideas for pondering
**Attention!!!** (may be a little out-of-date. Do not take those this subchapter very seriously. Still, you should not skip it)

pre-alpha version OUT-OF-DATE!!! of the SSL is at https://drive.google.com/a/salsitasoft.com/file/d/0B1tq-P8E2EQKSzJiTTFTbGtKRFA2UzNJQTRERnFGTUZHT3ZJ/edit?usp=sharing

I know, it looks pretty much like Scheme :)

The SSL does not support custom functions, so we have some problems with replicating the map(), forEach() and each() from javascript let alone when "this" is used in them.
 However, there is a kind-of-proof, that even the tough-looking code can be rewritten in a simple and elegant manner - http://pastebin.com/zPp3EpST

Custom function example(rewritten cleanupSel() form Magneto): http://pastebin.com/49dXRF6T however, this also became out of date, about 10 minutes ago - one needs to distinguish between arguments of the function and the structure it is chained into.

Another code. In the link below you can see a rewritten version of getGmail() function from Magneto http://pastebin.com/zwiu2Rnd
I'm also considering to use coffeescriptish syntax - http://pastebin.com/NmZJuu8a as suggested by Nikolay.

As for coffeescriptish syntax - on the similar note: I thought of rewriting it into javascriptish syntax and using jison parser (the same is used in coffeescript to compile into javascript) - sample code http://pastebin.com/wKV3M469

## Ideas
Everything is an array in JSON.
Because arrays can be nested, we are trying to eliminate the depth as much as possible (since depth worsens readability and hardens maintenance). So whenever the array would contain only one element, we can alternatively write use only this one element.

E.g. instead of `["contacts", ["!lowercase"]]` we can write `["contacts", "!lowercase"]`.


There are two main building blocks of a program. **Commands** and **selectors**.

### Commands
Commands start with exclamation mark and are followed by parameters.

General syntax: `['!commandName', par1, par2, par3,...]`

E.g. `['!concat', "Hello", " ", "World"]`

or `['!empty', ["div.menu", '!children', '!length']]`

**List of commands with their syntax:**
1. Basic datatypes `s` for string, `i` for int and `d` for double
we have the basic set of unary functions that return the basic types.
`['s', "Some string"]` returns "Some string", `['i', "69"]` returns 69 and `["d", 7.9]` returns 7.9 

1. Conditions `!le`, `!lt`, `!eq`, `!neq`, `!empty` and `!nempty`,

the first four take two arguments, the other take one argument.

E.g. `['!lt', "div users age", 18]`.

Notice this is an shortened syntax to ` ['!lt', ["div users age"], [18]]`.
Notice2: if one of the arguments is int/float then the engine will try to convert the other argument to that too.

2. Branches.

Syntax:
`[condition, if-body, else-body]`


Possible exception (still considering it): since we know the number of arguments each condition statements takes, we can lower the bracketdepth by ommiting them.

E.g. instead of `[['!lt', "div users age", 18, ["!setVal", "tmp_x", "underage"], ["!setVal", "tmp_x", "adult"]]`
we can write

`['!lt', "div users age", 18, ["!setVal", "tmp_x", "underage"], ["!setVal", "tmp_x", "adult"]]`

Note: one expression/idea is written in one command only! It means that in branch - we can write **only one command** in the if-body and else-body! Paradoxically it seems to be sufficient... 
3. Arithmetics

JS code:
`var length = ((toHour - fromHour) * 3600 + (toMin - fromMin) * 60) * 1000;`
can be rewritten as:

`{`

    _TMP : {

        delta_hours: ["-", ["getVal", "toHour"], ["getVal", "fromHour"]],

        delta_hours_sec: ["*", ["getVal", "delta_hours"], 3600],

        delta_mins:  ["-", ["getVal", "toMin"], ["getVal", "fromMin"]],

        delta_mins_sec :["*", ["getVal", "deltaMins"], 60],

    }

    length: ["*", 1000, ["+", ["getVal", "delta_hours_sec"], ["getVal", "delta_mins_sec"]]]

`}`

Note: In the future releases we may include mathjs-like expression evaluation library so that the whole expression can be rewritten into: 
`length: ["matheval", "((${1} - ${2}) * 3600 + (${3} - ${4}) * 60) * 1000", ["getVal", "toHour"],["getVal", "fromHour"],["getVal", "toMin"],["getVal", "fromMin"]]`

### Selectors
jQuery selectors have a very similar syntax:

`[jQuery selector, command, command,....]`

E.g. `["div.menu", '!capitalize', ["!replace", "awesome", ""]] `

Notice: sometimes a command does't have any additional parameters.
In that case we don't have to denote it as a separate array, but we can pass it a string (as we can see in "!capitalize" command). 

Plus, we have one more thing: 
In the main object there is a subobject _TMP used for temporary data. This is a part where you do all the preprocessing (firing off `!click()` events on certain elements so that some other elements will load) and assignments to temporary variables. 