After having the scraping part properly defined, we want to provide page editing functionality.
This means we want serrano be able to execute arbitrary _actions_ on the webpage.

An action is very similar to a scraping directive, only it uses a different set of commands.
Actions use templates, that means when we run an action, we often need to supply it with a template context.


    serrano.engine.exec(actions_unit, 'posli_mail', context);
    serrano.engine.exec(actions_unit, ['akce1', akce2], context)
   

### Commands
When executing some actions on a webpage, we often need to insert, delete or replace some content in the page. This is why actions have additional 'insert', 'delete' and 'replace' commands.

Syntax of the commands is below:
    
    ['!insert', <sel>, <insert_where>, <template>]
    // insert_where = "before" || "after"

    [!delete, <sel>],
    ['!replace', <sel>, <template>]

Example:

    [['$.myClass'],['>!insert', 'before', '{{name}}']]

### Templates
A template is simply a string. It contains variables, which get replaced with values when the template is evaluated.

Variables look like this:`{{ variable }}`. When the template engine encounters a variable, it evaluates that variable and replaces it with the result. Variable names consist of any combination of alphanumeric characters and the underscore ("_"). The dot (".") also appears in variable sections, although that has a special meaning, as indicated below. Importantly, you cannot have spaces or punctuation characters in variable names.

Use a dot (.) to access attributes of a variable.

Below you can see some examples of a template:

    "Peter"
    "My name is {{name}}"
    "My name is {{person.name}}"

