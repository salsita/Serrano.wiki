## Page rules
Now when we have defined both scraping units (objects associated with an actual page) and actions (named instructions associated with a page), we can bundle those two together and create an object that contains everything associated with a given page. We call that a _rules_ object and it has the following syntax:

    rules = {
      scraping: <scraping-unit-or-object>,
      actions: <action-directive-or-object>
    };

    scraping-unit-or-object = <scraping-unit> || {
      <scrap_name:string>: <scraping-unit>, 
      <scrap_name:string>: <scraping-unit>,
      ...
    }
    

    action-directive-or-object = <action-directive> || {
      <act_name:string>: <action-directive>,
      <act_name:string>: <action-directive>,
      ...
    }

    action-directive = <scraping-directive>, only uses different 
      set of commands from those used in scraping

## Global document
Now when we have defined the rules object as an object that is associated with an actual page, we need to create a more abstract structure that defines which rules are associated to which page. This object is called the  _document item_, or shortly, the _item_, and all these items can be grouped into the top-level structure called the _global document_, or shortly, the _document_. In other words, an array of document items is called the document.

An item defines the requirements that must be matched by the actual URI to be associated with the rules object. If multiple items in the document match the URI, then the item with the highest priority is selected.

### Document item
The document item is an object with four possible properties. _Domain_ is the first mandatory property. 
Then, there are the _regexp_ and the _path_ properties, that are used for further filtering. These properties are optional. The last property is the rules object that is returned then all the properties above match the current URI.

### Default item
Is any item that has the _domain_ attribute value set to `*`. This item matches all URLs, but has the lowest priority. 

### Priority of items
First criterium is the length of a domain. Length is defined as a number of dots(.) in the domain.
E.g. length of `*` is 0, lenght of `google.com` is 1 and the length of `maps.google.com` is 2. Higher length implies higher priority.

The next criterium for priority is determined by other fields. _Regexp_ field has higher priority than _path_ field. Both fields are optional and they cannot be used at once.

Below is the formal grammar definition:

    // scraping document is the most top-level structure 
    // and consists of scrap-doc-items
    global-document = [<document-item>,...]
    document-item = { 
      // domain is mandatory, and must *not* have the trailing slash, 
      // so 'google.com' and 'maps.google.com' are correct, but 'www.google.com/' is not
      domain: <string>,

      // optional, used for matching the URI
      regexp: <string>,
      // optional, used for matching URN, must have leading slash, 
      // so that "/" and "/company" are valid addreses, whereas "company" is not
      path: <string>,

      // mandatory, the unit to be scraped, if the items above were correctly matched
      rules: <rules>
    }

## Example usage:

    var serrano = require('../serrano');
    serrano.document.load(<global-document>);
    var rules = serrano.document.getRules(uri);
    
    serrano.engine.setRules(rules);
    
    // scraping part
    // rules.scraping is a A) scraping unit
    serrano.engine.scrape().then(function(result)) {/*manipulation w the result*/});

    // B) complex object (scr_name is the key in the object)
    serrano.engine.scrape(scr_name).then(function(result)) {/*manipulation w the result*/});
    
    // action part
    // rules.actions is an A) action directive
    serrano.engine.exec({name: 'Bill'});
    
    // B) complex object (act_name is the key in that object)
    serrano.engine.exec(act_name, {name: 'Bill'});
