_**This draft is unfinished, basically it is just a bunch of ideas how the actions part should look like in the future.**_

Question: actions cannot be set before gathering the context...

## First possible solution
This first version doesn't need any feature from the scraping language itself. It's build from scratch and it's quite neat.

    // actions is simply an array of individual actions
    actions = [action,...] 

    // in each action we have to specify the content (template), where should be places (selector) and
    // what kind of placement it should be (placing before/after the element)
    action: [<where>, <do_what>, <template>]

    // jQuery selector, e.g "#myId"
    where = <string> 

    // "insertBefore" | "insertAfter" | "replace" | "delete"
    do_what = <string> 

    // e.g. "<strong> {{ person.surname }}</strong>" // returns <strong>Kaspar</strong> ;-)
    template = <string>

That motivates us to split the serrano api into the following modules: `serrano.scraper` and `serrano.action`.
Something like this: 

    serrano = {
      logger: {/* logger from current API */}
      scraper: { // basically the whole current public API [*1] would belong here. Except the logger.
        document: {load(), unload(), getUnit(),...},
        engine: {scrapeUnit(unit)},
        testing: {...}
      },
      action: {
        document: {load(), unload(), getUnit()},
        engine: {executeActionUnit(unit, <context>)}
      }
    }

    context = any kind of JSON file. Usually the <scraping-result> 
      i.e. the result we get from execution of the scraping unit.

[*1] = [current public API](https://github.com/salsita/Serrano/wiki/(draft)Serrano-public-API)

Usage:

    var scraper = require('./serrano').scraper;
    //... obtain the scraping result, several lines skipped
    //...  ...

    // <unit> selected in one of those skipped lines
    // scrapingResult is the context for the template
    var scrapingResult = scraper.scrapeUnit(<unit>); 

    var action = require('./serrano').action;
    action.document.load(<actionDocument>); // load the action document
    var actionUnit = action.document.getUnit(<uri>);

    action.engine.executeActionUnit(actionUnit, scrapingResult);
   
## Second solution
  
    TODO, in progress. I'm thinking, what commands would from the serrano would we use... 
    For now it looks that we would only need selectors... Can you think of any?
