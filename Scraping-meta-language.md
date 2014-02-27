# Motivation & philosophy
The Serrano Scraping Language(SSL) is a domain specific language designed to be very **lightweight** (meaning easy to write in and hopefully also easy to write a compiler for), **concise**(easy tasks should require little code), yet powerful enough to parse and preprocess data from **most** websites without any external JS.
 Another goal was to make it **"non-procedural"**, meaning that there is no assignment operator except for the assignment in the output data structure. The goal is **not** to design a robust touring-complete language with hundreds of features.
 
# Requirements
Programs in SSL will be written in JSON (to be easy to process&compile) and compiled into javascript by javascript.

## Basic features
There is a number of things such language must be able to handle to be usable at least at the basic level.
These things include:
### Data extraction from DOM 
This is an obvious one.
### Function chaining 
Chaining keeps the code short and since we have no primary assignment operator (=), this is the only way to obtain more complex things and processing data.

### Small subset of basic functions
 Such as: concat, tolowercase, touppercase, length (length is a method), ajaxget, ajaxpost,...

### Built-in each() 
The language should be able to distinguish whether is a chaining function called on a simple object or an array of objects and behave accordingly (when called on an array, call each() in the background)

## Advanced features
Sometimes we need to make more complex data manipulation, so these features should help it.

### Simple if-else statements
Without the explicit elseif statement allowing only <=, <, ===, !=
We can call them "le", "lt", "eq", "neq" 
  
### filter()
Takes a condition as an argument. Returns filtered array.

### Using temporary variables
Sometimes it is needed for the sake of simplicity, but they should only be used when really needed.

### Unlimited depth of a structure 
Although using flat structure is encouraged (for simplicity reasons)

#Drawbacks 
This approach has several drawbacks than are important to consider.
First, since the language is used mainly scraping, and simple processing, is may be quite hard (close to impossible) to do some complex stuff with it. Including:  parsing date and time from all the formats etc.
Also, as SSL is non-procedural-like, there is no explicit for and while loop. Plus, there is no custom function definition. 

# Dealing with the drawbacks
There are basically two ways of dealing with them. The first one is to rethink the architecture is the language and extend it. The second one is to use some other lightweight language instead of creating this one, for example coffeescript modification.

# Quick examples
pre-alpha version of the SSL is at https://drive.google.com/a/salsitasoft.com/file/d/0B1tq-P8E2EQKSzJiTTFTbGtKRFA2UzNJQTRERnFGTUZHT3ZJ/edit?usp=sharing


