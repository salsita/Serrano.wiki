The purpose of this page is to describe the key building blocks of serrano.
The first section will describe them more in the general sense, the second section will focus on the formal description of the grammar.
 
## Informal description
The smallest building block worth noticing is the _scraping instruction_ or the _scraping directive_.
It's a single instruction whose value is stored in a variable.
We can make an arbitrarily complex JSON out of these scraping instructions that can look like this
    
    movie = {
      title: [['$h2'], ['>!at', 2], ['lower]],
      time: {
        start: <another scraping instruction>
        end: <scraping instruction>   
      }
    }
This object is called a _scraping query_. After processing it, the serrano interpreter returns something like this:

    movie = {
      title: "The Hobbit",
      time: {
        start: '8:00pm'
        end: '10:41'
      }
    } 

This object is called the _scraping result_. So now we have these simple structures that can be applied to the HTML document. Now, assuming we have a HTML document and have this scraping query, how can we make sure, that the document is loaded (ajaxed) properly? Well, we bundle this scraping query into something bigger, something that we call a _scraping unit_. This scraping unit is a JSON structure which has fields that first check if the document is fully prepared for scraping. That means, the elements we want to scrape are loaded, some essential pre-actions are performed (sometimes a user must click on some element to load other elements, so we can simulate clicks there...), some temporal values are set, etc.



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

`<scrap-unit>` and the rest is described in https://github.com/salsita/Serrano/wiki/Scraping-Language-Spec#scraping-unit

