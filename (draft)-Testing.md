**we discussed this at length on serrano channel. I'll write the draft below, please review it and eventually insert into the main documentation. This belongs into "scraping unit" section. this should be the third, or the fourth paragraph of that document **

Since the web pages change all the time, we need to have some control mechanism that checks if the scraped elements on the page are the same and their content is valid. This is ensured by the _tests_ property.
Tests are, naturally, executed before the scraping of the result takes place.

Below is the description of the formal grammar:

    tests = [<test>, ...] // in the scraping unit we have a field tests and that is simply an array of test elements
    test = { // test element has to have exactly one if this fields (instruction, path, storage)
      instruction: <scraping instruction>
      path: <string> // a path to the element in the JSON. For example in the Definitions doc   above, we could refer to individual elements as "title", or "time.start". This might be a post test
      storage: <string>// key in the storage that is fetched in the storage, also maybe a posttest

      type: <string> // optional, possible values "string", "array", "number",...
      validators: [<validator>,...] // array of validators
    }
    validator = { // at least one of the fields is mandatory
      regexp: <string>,
      length: <int>,
      range: [<int>, <int>] // [from, to]
    } || <string>; //sometimes a validator can be defined as a nullary function and then we can define it as a simple string instead of a structure. Examples can be: "nempty", "positive", "natural", that refer to not empty array/string, positive and natural numbers, respectively. 
