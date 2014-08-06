**we discussed this at length on serrano channel. I'll write the draft below, please review it and eventually insert into the main documentation. This belongs into "scraping unit" section. this should be the third, or the fourth paragraph of that document **


Since the web pages change all the time, we need to have some control mechanism that checks if the scraped elements on the page remained the same and their content remained valid. This is ensured by the _tests_ property.
Tests are, naturally, executed before the scraping of the result takes place.
Even when some tests fail, serrano still **does** interpret the scraping query.

Tests part consists of individual tests. Each test is testing one scraping instruction 
and can test various properties of it, such as type, size, range, etc.

Below is the description of the formal grammar:

    // tests is a field in the scraping unit and consists of individual tests
    tests = [<test>, ...] 
    
    test = {
      // test element has either the `instruction` or the `storage` property 
      instruction: <scraping instruction>

      // TODO - maybe not needed. Primarily wanted to be able to test the temp variables in storage.
      // but as I'm thinking, this might not be needed. 
      storage: <string>, 

      // optional, possible values "string", "array", "number", "object"...
      type: <string>, 

      // array of additional validators
      validators: [<validator>,...] 
    }
  
    // A validator can be either an object or a string.
    // Object validators are given some parameters. Such validators include
    // a regexp validator (it is given a regular expression),
    // a length validator(it is given a length of the structure)
    // or a range validator (given the lower and upper bound of the number).
    // However, sometimes no parameters are needed. In than case we 
    // talk about string validators.
    // Some possible validators are "empty", "nempty", "positive" and "natural"
    // that assert that the tested object is empty, not empty,
    // a positive number and a natural number, respectively. 
    validator = { 
      regexp: <string>,
      length: <int>,
      range: [<int>, <int>] // [from, to]
    } || <string>; 

#### Output
If a test fails, it is logged and reported by the Logger module in the following format:
  
    report = [test_report,...]
    test_report = {
      test: <test> // the whole test object copied
      error:  <cause>
    }
    // exception object or string that explains the cause of the failure
    cause = <object> || <string>

If a test succeeds, nothing is reported.