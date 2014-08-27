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

Now, assuming we have a HTML document and have a scraping query, how can we make sure that the document is loaded (ajaxed) properly? Well, we bundle this scraping query into something bigger, something that we call a _scraping unit_. This scraping unit is a JSON structure which has fields that first check if the document is fully prepared for scraping. That means, the elements we want to scrape must be loaded, some essential pre-actions are performed (sometimes a user must click on some element to load other elements, so we can simulate clicks there...), some temporary values are set, some pre-tests are run etc.

Apart from scraping, serrano also allows us to edit the html document. We edit the document using _actions_.
An action is very similar to scraping instruction, only it has a little extended set of commands (such as !delete, !insert,...).


Now imagine, you are browsing the web and you have all these scraping units. How do you know what scraping unit should be processed on what page? For that you need a more high-level structure and that is called a _document item_, or shortly, an _item_. This item contains a complete specification of URI(in terms of domain name, path name, regexp, etc) on which a unit can be processed.
And finally, you have this big _scraping doc_ which is an array of all scrap doc items. This scraping doc is the complete information that is given to the serrano for processing.  


##  Formal grammar description

    // scraping document is the most top-level structure 
    // and consists of scrap-doc-items
    scraping-document = [<scrap-doc-item>,...]
    scrap-doc-item = { 
      // domain is mandatory, and cannot have the trailing slash, 
      // so 'google.com' and 'maps.google.com' are correct, but 'www.google.com/' is not
      domain: <string>,
 
      // optional, used for matching the URI
      regexp: <string>,
      // optional, used for matching URN, must have leading slash, 
      // so that "/" and "/company" are valid addreses, whereas "company" is not
      path: <string>,

      // mandatory, the unit to be scraped, if the items above were correctly matched
      unit: <scrap-unit>
    }

`<scrap-unit>` and the rest of the grammar, namely a [scraping unit](https://github.com/salsita/Serrano/wiki/Scraping-Language-Spec#scraping-unit) and a [scraping directive](https://github.com/salsita/Serrano/wiki/Scraping-Language-Spec#scraping-directive) is described on the page linked.