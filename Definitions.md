The purpose of this page is to describe the key elements of serrano, to make it easier to talk about etc.
Before reading this, please make sure you understand what is the difference between URI and URL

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
      unit: <scraping unit>
    }

    scraping-unit = {
      waitFor:...
    }