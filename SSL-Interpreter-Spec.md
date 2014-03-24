As stated in the spec, everything is a command, under the hood. A command has a head and a body.
`['!commname', arg1, ...]`. So first, before anything else happens, all the syntactic sugars in the expression are transformed into the command.

Transformations are following:
* `['$_selector_', arg1, arg2,...]` -> `[['!jQuery', '_selector_'], arg1, arg2,...]`
*` [_something_, '!_commandWithoutArguments_', _somethingElse_]` -> `[_something_, ['!_commandWithoutArguments_'], _somethingElse_]`
