The purpose of this page is to describe the key building blocks of serrano.
The first section will describe them more in a general sense, the second section will focus on the formal description of the grammar.
 
## Informal description
The smallest building block worth noticing is the _scraping instruction_ or the _scraping directive_.
It's the smallest piece of information whose value can be stored in a variable.
Several examples of scraping instructions:

    ["$p"]
    ["!replace", "hello world", "hello", "goodbye"]
    [["!h1"], [">!at", 3], ["!upper"]]

We can make an arbitrarily complex JSON out of these scraping instructions that can look like this:
    
    movie = {
      title: [['$h2'], ['>!at', 2], ['lower]],
      time: {
        start: <another scraping instruction>
        end: <scraping instruction>   
      }
    }
This object is called a _scraping query_.  This object is futher passed to serrano interpreter which replaces the scraping instructions with their result, so it will return something like this:

    movie = {
      title: "The Hobbit",
      time: {
        start: '8:00pm'
        end: '10:41'
      }
    } 

This object is called the _scraping result_. 

Recap: when we create a JSON object called scraping query and pass it to the interpreter along with the current HTML, we the serrano interpreter will return the scraping result object.

Now imagine that the HTML page loads data via ajax (after certain events) and we want to scrape the input from ajax. Sometimes we need to do some preparatory actions in order to load the necessary data and to prepare the page for scraping. For this we have an object called _scraping unit_. This object has the scraping query bundled together with the preparatory actions.

Apart from scraping, serrano also allows us to edit the html document. We edit the document using _actions_.
An action is very similar to scraping instruction, only it has a little extended set of commands (such as !delete, !insert,...).

Since we like bundling things together, there is an object called _rules object_  or simple the _rules_ that contains all the scraping units and actions that can run on a specific page.

Now imagine, you are browsing the web and you have all these rules objects. How do you know what rules object is tied to which page? For that you need a more high-level structure and that is called a _document item_, or shortly, an _item_. This item contains a complete specification of URI(in terms of domain name, path name, regexp, etc) along with the corresponding rules object.
And finally, you have a structure called the  _global document_ which is an array of all document items. It is some kind of "database" that is given to serrano and fully determines the behavior of serrano. 

##  Formal grammar description

    // global document is the most top-level structure 
    // and consists of document-items
    global-document = [<document-item>,...]
    document-item = { 
      // domain is mandatory, and must not have a trailing slash, 
      // so 'google.com' and 'maps.google.com' are correct, but 'www.google.com/' is not
      domain: <string>,
 
      // optional, used for matching the URI
      regexp: <string>,
      // optional, used for matching URN, must have leading slash, 
      // so that "/" and "/company" are valid addreses, whereas "company" is not
      path: <string>,

      // mandatory, the rules object that corresponds to the page if the items above were correctly matched
      rules: <rules>
    }

`<rules>`  and the rest of the grammar, namely a [scraping unit](https://github.com/salsita/Serrano/wiki/Scraping-Language-Spec#scraping-unit) and a [scraping directive](https://github.com/salsita/Serrano/wiki/Scraping-Language-Spec#scraping-directive) is described on the page linked.