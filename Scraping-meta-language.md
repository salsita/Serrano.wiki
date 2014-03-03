# Motivation & philosophy
The Serrano Scraping Language (SSL) is a domain specific language designed to be very **lightweight** (meaning easy to write in and hopefully also easy to write a compiler for), **concise**(easy tasks should require little code), yet powerful enough to parse and preprocess data from **most** websites without any external JS.
 Another goal was to make it **"non-procedural"**, meaning that there is no assignment operator except for the direct assignment in the output data structure. The goal is **not** to design a robust touring-complete language with hundreds of features but an easy-to-use language that can deal with most common problems in a nice way.
 
# Features
Programs in SSL will be written in JSON (to be easy to process&compile) and compiled into javascript by javascript.

## Basic features
There is a number of things such language must be able to handle to be usable at least at the basic level.
These things include:
### Data extraction from DOM 
This is an obvious one. SSL uses jQuery under the hood, so we have full jQuery selector support included.

### Function chaining 
Chaining keeps the code short and since we have no primary assignment operator (=), this is the only way to obtain more complex things and processing data.

### Small subset of basic functions
 Basic text processing: concat, tolowercase, touppercase, replace, match, length,...
 
 Basic typecasting: toString, toInt,...

 Basic ajaxwork: ajaxget, ajaxpost, ...

 Basic arithmetic operations like "+", "-", "*", "/".

 Array operations: getAt(), merge, mergeSet(merge&remove duplicities)

### Built-in each() (implicit iteration)
The language should be able to distinguish whether is a chaining function called on a simple object or an array of objects and behave accordingly (when called on an array, call each() in the background)

## Advanced features
Sometimes we need to make more complex data manipulation, so these features should help it.

### Simple if-else statements
Without the explicit elseif statement, allowing only <=, <, ===, !=, empty, !empty
We can call them "le", "lt", "eq", "neq","empty", "nempty" respectively. 
  
### filter()
Takes a condition as an argument. Returns filtered array.

### "Assignment" operator
We do not support a primary assignment operator as known in procedural languages. 
However, we allow to assign values to properties of the structure via functions getVal,setVal and delVal.

### Unlimited depth of a structure 
Although using flat structure is encouraged (for simplicity reasons).

#Drawbacks 
This approach has several drawbacks than are important to consider.
First, since the language is designed mainly scraping, and **simple** text processing, is may be quite hard to do some complex stuff with it. Including: parsing date and time from all the formats.

Also, as SSL is non-procedural-like, there is no **explicit** for and while loop (but still, they can be used implicitly when chaining) and there is no recursion which cuts down on the expressive power of the language.

Plus, there is no custom function definition which means no recursion and no need for functions like map() and reduce().

In addition, polish notation is used and that may be little hard to read/write.

# Dealing with the drawbacks
There are several ways of dealing with them. 
The first one is to extend the architecture of the SSL and add some other features, such as custom function definition, and extend the basic set of functions (add those that are really hard to write in SSL). 

Another way is to rethink the design from the ground and make it more expressive by default.
One of the ways to do this to use coffeescriptish syntax instead of JSON and then to "compile it". The problem of this approach is that it can be harder to implement and would make the SSL somewhat less lightweight.

# Quick examples
pre-alpha version of the SSL is at https://drive.google.com/a/salsitasoft.com/file/d/0B1tq-P8E2EQKSzJiTTFTbGtKRFA2UzNJQTRERnFGTUZHT3ZJ/edit?usp=sharing

I know, it looks pretty much like Scheme :)


(beware: raw material below,needs to be rewritten, read on your own risk)

#Basic syntax:

## Code example
Let's start with some code. In the link below you can see a rewritten version of getGmail() function from Magneto http://pastebin.com/zwiu2Rnd

# Ideas
Everything is an array in JSON (I'm considering to use coffeescriptish syntax - http://pastebin.com/NmZJuu8a as suggested by Nikolay).
Since everything is an array and they can go quite deep, we are trying to eliminate the depth as much as possible (since the deeper is goes, the harder it is to maintain).

There are two main building blocks of a program. Commands and selectors.
Commands start with exclamation mark and are followed by parameters.
General syntax: ['!commandName', par1, par2, par3]
E.g. ['!concat', "Hello", " ", "World"]
or ['!eq', ["div.menu", '!children', '!length']]

jQuery selectors have a very similar syntax:
[selector, chaining command, chaining command,....]
E.g. ["div.menu", '!capitalize', ["!replace", "awesome", ""]] 

Plus we have one more thing: 
There is a subobject PREPROCESS in the main object. This object is mainly used as a storage for temporary variables - so that it improves the readability. Plus, can be used for additional actions like mouse-click events (sometimes one needs to click of a specific element, to load some additional DOM elements that need to be parsed.