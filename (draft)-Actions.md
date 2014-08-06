## Actions
Apart from data scraping functionality, serrano also offers page editing functionality.
This means serrano is able to execute arbitrary _actions_ on a webpage.

An action is very similar to a scraping directive, only it uses a different set of _commands_.
Actions support _templates_, and templates are supplied with a _context_.
   
### Commands
When we execute actions, we often need to insert, delete or replace some content in the page. This is why actions can use additional `!insert`, `!delete` and `!replaceWith` commands.

Description of the commands is below:

    // insert_where = "before" || "after"    
    ['!insert', <sel>, <insert_where>, <template>]

    [!delete, <sel>],
    ['!replaceWith', <sel>, <template>] // named because of name collision with !replace command

Examples:

    [['$.myClass'],['>!insert', 'before', '{{name}}']]
    [['$.toBeDeleted'], ['>!delete']]
    [['$.shoppingCartPriceUsd'], ['>!replaceWith', 'It costs {{price}} €.']]

### Templates
A template is simply a string. It contains variables, which get replaced with values when the template is evaluated.

Variables look like this:`{{ variable }}`. When the template engine encounters a variable, it evaluates that variable and replaces it with the result. Variable names consist of any combination of alphanumeric characters and the underscore ("_"). The dot (".") also appears in variable sections, although that has a special meaning, as indicated below. Importantly, you cannot have spaces or punctuation characters in variable names.

Use a dot (.) to access attributes of a variable.

Below you can see some examples templates:

    'Peter'
    'Color or this page is {{color}}'
    'My name is {{person.name}}'

`TODO:` points to consider:filter {{name | default "Tomas"}}, {{name | striptags}}, for and while loop... 
next: what to do, when there is a variable in template that does not have context supplied? log error? or simply print the raw unreplaced text?

### Template context
Template context is simply an object that supplies templates variables with values.
For example, for filling in the template examples above, we could provide them with the following context:

    {
      color: 'red',
      person: {
        name: 'Bob',
        age: 42
      }
    }
