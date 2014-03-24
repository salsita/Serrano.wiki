As stated in the spec, everything is a command, under the hood. A command has a head and a body.
`['!commname', arg1, ...]`. 

# Syntactic sugar
First, before anything else happens, all the syntactic sugars in the expression are transformed into the command.

Transformations are following:
* `['~selector', ...]` -> `['$selector', '!arr', ... ]`
* `['=selector', ... ]` -> `['$selector', [ '!call', 'text' ], ... ]`
* `['$selecto_',...]` -> `[['!jQuery', 'selector'], ,...]`
* `[..., '!commandWithoutArguments', ...]` -> `[..., ['!commandWithoutArguments'], ...]`

Notice: sometimes a part of code has to be transformed twice.

# Interpreting

Once we have transformed everything into commands, the interpretation is fairly easy:
The interpreter always takes the next command in the expression and evaluates it, recursively, using a function called _evaluateExpression_. 


