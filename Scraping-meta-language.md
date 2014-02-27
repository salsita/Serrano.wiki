# Motivation & philosophy
The Serrano Scraping Language(SSL) is a domain specific language designed to be very **lightweight** and **simple**, yet powerful enough to parse and preprocess data from **most** websites. Another goal was to make it **"non-procedural"**, meaning that there is no assignment operator except for the assignment in the output data structure. 


 
# Requirements
Programs in SSL will be written in JSON and compiled into javascript by javascript.

There is a number of things such language must be able to handle to be usable at least at the basic level.
These things include:
* data extraction from DOM (obviously)
* function chaining (chaining keeps the code short and since we have to assignment operator, this is the only way of obtaining more complex things)
* specific functions: concat, tolowercase, touppercase, length (length is a method),...
* built-in each() 

Sometimes we need to make more complex data manipulation, so these features should help it.
* simple if-else statements (without the explicit elseif statement, just <=, <, =, !=) 
* filter
* using temporary variables (sometimes it is needed for the sake of simplicity, but they should only be used when really needed)
* unlimited depth of a structure (although using flat structure is encouraged, for the sake of simplicity)

## Explanation for the features


drawbacks - parse time & date, read until block, complex touring-like activities
not sure about function definition, no 

# Quick examples
pre-alpha version of the SSL is at https://drive.google.com/a/salsitasoft.com/file/d/0B1tq-P8E2EQKSzJiTTFTbGtKRFA2UzNJQTRERnFGTUZHT3ZJ/edit?usp=sharing
