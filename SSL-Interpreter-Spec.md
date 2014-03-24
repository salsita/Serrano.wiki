As stated in the spec, everything is a command, under the hood. A command has a head and a body.
`['!commname', arg1, ...]`. 

# Syntactic sugar
First, before anything else happens, all the syntactic sugars in the expression are transformed into the command.

Transformations are following:
* `['~selector', ...]` -> `['$selector', '!arr', ... ]`
* `['=selector', ... ]` -> `['$selector', [ '!call', 'text' ], ... ]`
* `['$_selector_',...]` -> `[['!jQuery', '_selector_'], ,...]`
* `[..., '!_commandWithoutArguments_', ...]` -> `[..., ['!_commandWithoutArguments_'], ...]`

Notice: sometimes a part of a code has to be transformed twice.

