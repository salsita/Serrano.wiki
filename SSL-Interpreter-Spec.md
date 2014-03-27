The text below describes how the SSL interpreter works, plus in the end, documents all the commmands with their precise arguments.

# Interpreter
The intepreter works in two steps. First, it replaces all the syntactic sugar with its command equivalents.
Then, it interprets the instructions. 

Remember: as stated in the [Scraping Language Spec](https://github.com/salsita/Serrano/wiki/Scraping-Language-Spec), everything is a command, under the hood. A command has a head(first item of the array=commname) and a body(the rest).
`['!commname', arg1, ...]`. Instruction is an array of commands (under the hood!), i.e.  `[command, command, ...]`. 

# Syntactic sugar
First, before anything else happens, all the [Syntactic sugar](http://en.wikipedia.org/wiki/Syntactic_sugar) in the expression is transformed into a command.

Transformations are following:
* `['~selector', ...]` -> `['$selector', '!arr', ... ]`
* `['=selector', ... ]` -> `['$selector', ['!call', 'text'], ... ]`
* `['$selector',...]` -> `[['!jQuery', 'selector'],...]`
* `[..., '!commandWithoutArguments', ...]` -> `[..., ['!commandWithoutArguments'],...]`

Notice: if the engine did exactly these replacements, we would need  more steps in some cases
(e.g. `['~selector', ...]` -> `['$selector','!arr', ... ]` -> `[['!jQuery', 'selector'], '!arr' ,...]` ->
`[['!jQuery', 'selector'], '!arr',...]` -> `[['!jQuery', 'selector'], ['!arr'],...]`).
So these replacements are there for demonstration purposes only and we can make it faster by immediate replacement into the final form.

# Interpreting
With some level of ignorance we can basically say that the commands

Once we have transformed everything into commands, the interpretation is fairly easy.


Input: expression := `[command1, command2, command3,...]`
**Algorithm:**
firstArgument = undefined
command = expression.shift()
while (expression is not empty)
    if (firstArgument)