Now when we have defined the scraping unit as an object that is associated with an actual page, we need to create a more abstract structure that defines which scraping unit runs on what page.
This object is called a _scraping doc item_, or shortly, an _item_, and all these items can be grouped into the top-level structure called the _scraping document_, or shortly, the _document_. In other words, an array of scraping doc items is called a scraping document.

Scraping doc item defines the requirements that must be matched by the actual URI to run the scraping unit.
If multiple items in the document match the URI, then the item with the highest priority is selected.

### Scraping doc item
Scraping doc item is an object with four possible properties. _Domain_ is the first mandatory property. 
Then, there is the _regexp_ and the _path_ property, that are used for further filtering. These properties are optional. The last property is the scraping unit that is returned then all the properties above match the current URI.

### Default scraping doc item
Is any item that has the _domain_ attribute value set to "*". This item matches all URLs, but has the lowest priority. 

### Priority of items
First criterium is the length of a domain. Length is defined as a number of dots(.) in the domain.
E.g. length of google.com is 1, length of maps.google.com is 2. Higher length implies higher priority.

The next criterium for priority is determined by other fields. _Regexp_ field has higher priority than _path_ field.  

Below is the formal grammar definition:

    // scraping document is the most top-level structure 
    // and consists of scrap-doc-items
    scraping-document = [<scrap-doc-item>,...]
    scrap-doc-item = { 
      // domain is mandatory, and cannot have the trailing slash, 
      // so 'google.com' and 'maps.google.com' are correct, but 'www.google.com/' is not
      domain: <string>,

      // user may specify either regexp or path, or none. But not both. 
      // optional, used for matching the URI
      regexp: <string>,
      // optional, used for matching URN, must have leading slash, 
      // so that "/" and "/company" are valid addreses, whereas "company" is not
      path: <string>,

      // mandatory, the unit to be scraped, if the items above were correctly matched
      unit: <scrap-unit>
    }