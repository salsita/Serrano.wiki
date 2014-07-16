**we discussed this at length on serrano channel. I'll write the draft below, please review it and eventually insert into the main documentation. This belongs into "scraping unit" section. this should be the third, or the fourth paragraph of that document **


Since the web pages change all the time, we need to have some control mechanism that checks if the scraped elements on the page are the same and their content is valid. This is ensured by the _tests_ property.
Tests are, naturally, executed before the scraping of the result takes place.
When some tests fail, serrano still **does** interpret the scraping query.

Below is the description of the formal grammar:

    // tests is a field in the scraping unit and consists of individual tests
    tests = [<test>, ...] 
    
    test = {
      // test element has either the `instruction` or the `storage` property 
      instruction: <scraping instruction>

      // key in the storage 
      // TODO - maybe not needed. Primarily wanted to be able to test the temp variables.
      // but as I'm thinking, this might not be needed. 
      storage: <string> 

      // optional, possible values "string", "array", "number", "object"...
      type: <string> 

      // array of additional validators
      validators: [<validator>,...] 
    }
  
    // A validator can be either an object or a string.
    // Object validators are given some parameters. Such validators include
    // a regexp validator (it is given a regular expression),
    // a length validator(it is given a length of the structure)
    // or a range validator (given the lower and upper bound of the number).
    // However, sometimes no parameters are needed. In than case we talk about string validators.
    // some possible validators are "empty", "nempty", "positive" and "natural"
    // that assert that the tested object is empty, not empty, a positive number and a natural number,
    // respectively. 
    validator = { 
      regexp: <string>,
      length: <int>,
      range: [<int>, <int>] // [from, to]
    } || <string>; 