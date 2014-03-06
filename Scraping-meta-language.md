# Motivation & philosophy
The Serrano Scraping Language (SSL) is a domain specific language designed to be **lightweight** (meaning easy to write in and hopefully also easy to compile), **concise**(easy tasks should require little code), yet powerful enough to parse and preprocess data from **most** websites without any external JS.
 Another goal was to make it **in-place** and **"non-procedural"-like**, i.e. that the instructions are written in a structure that itself suggests the format of the output. The goal is **not** to design a robust touring-complete language with hundreds of features and capabilities similar to programming languages but an easy-to-use language that can deal with most common problems in a nice way.
 
# Language structure & features
Programs in SSL will be written in JSON (to be easy to process&compile) and compiled into javascript by javascript.

## Basic features
There is a number of things such language must be able to handle to be usable at least at the basic level.
These things include:
### Data extraction from DOM 
One of the most important operations this language needs to do is data extraction from web.
In SSL, we decided to use  jQuery under the hood, so we have full CSS selector support + some additional selectors added by jQUery.

### Function chaining 
Chaining keeps the code short and easy to read, so we believe this should be one of the core features, especially since we don't want to use assignment operator when not needed.

### Small subset of basic functions
The emphasis is on the word **basic**. These functions are **not** necessarily equivalents to javascript functions with the same name. Functions such as ajaxget/ajaxpost can **not** get a function as an input parameter, etc.

 Basic text processing: concat, tolowercase, touppercase,capitalize, replace, match, length,...
 
 Basic typecasting: toString, toInt, toArray,...

 Basic ajaxwork: ajaxget, ajaxpost, ...

 Basic arithmetic operations like "+", "-", "*", "/".

 Array operations: getAt(), merge, mergeSet(merge&remove duplicities)

### Built-in each() (implicit iteration)
The language should be able to distinguish whether is a chaining function called on a simple object or an array of objects and behave accordingly (when called on an array, call each() in the background)

## Advanced features
Sometimes we need to make more complex data manipulation, so these features should help it.

### Simple conditions
There are only a few: <=, <, ===, !==, empty and nonEmpty.
We can call them "le", "lt", "eq", "neq","empty", "nempty" respectively.
 
### Simple if-else statements
Without the explicit elseif statement. Takes a condition and branches.
  
### filter()
Takes a condition. Returns filtered array.

### Simple arithmetics
Operations like additions, extraction, multiplication and division supported.

### "Assignment" operator
We want to minimize the use of an assignment operator.
However, in more robusts scripts, the code without some assignment operator would be very painful to read and write, so we allow to assign values to properties of the structure via functions getVal,setVal and delVal.

### Unlimited depth of a structure 
Although using flat structure is encouraged (for simplicity reasons).

#Drawbacks 
This approach has several drawbacks than are important to consider.
First, since the language is designed mainly for scraping, and **simple** text processing, is may be quite hard to do some complex stuff with it. Including: parsing date and time from all the formats.
And example of a site where parsing is (almost) impossible without custom external javascript functions is Facebook 

Also, because SSL is non-procedural-like, there is no **explicit** for and while loop (but still, they can be used implicitly when chaining) and there is no recursion which cuts down on the expressive power of the language. But since this is quite an uncommon operation, we believe this won't make SSL less applicable.

Plus, there is no custom function definition which further means no recursion and no need for functions like map() and reduce().

On the top of that, polish notation is used and that may be little hard to read/write.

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