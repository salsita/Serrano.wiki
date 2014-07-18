## First possible solution
This first version doesn't need any feature from the scraping language itself. It's build from scratch and it's quite neat.

    // actions is simply an array of individual actions
    actions = [action,...] 

    // in each action we have to specify the content (template), where should be placed (selector) and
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
In this case I believe we do not need to split serrano into serrano.scraper and serrano.actions.
We use serrano rules and the demo looks like this:

### 2a)
In this version we manipulate quite freely with context, that is something kind of internal, we may not want to allow this.

    var serrano = require('./serrano');

    // this would create the general context object 
    // (now it is just an internal function we use in commands)
    // contains `$`, `storage`, and `interpretScrapingUnit` properties
    var ctx = serrano.scraper.engine.createContext(); 

    ctx.template = {name: 'John'};
    var actions_unit = <scrap-unit>;
    serrano.engine.scrapUnit(actions_unit, ctx);

### 2b)
Context is unchangable, only new things can be added.

    var serrano = require('./serrano');

    // Context is an object built from scratch
    // Context is divided into private and public context and they are merged. 
    // Public context may not rewrite private context.
    var publicCtx = {}; 
    publicCtx.template = {name: 'John'};
    var actions_unit = <scrap-unit>;
    serrano.engine.scrapUnit(actions_unit, publicCtx); 

In this case the context is better protected, since we cannot change the default context, we can only add new items.


### Commands
In both cases 2a) and 2b) we need to add commands 'insert', 'delete' and 'replace'. 
Scraping instructions would look like this:

    [['$.myClass'],['>!insert', 'before', '{{name}}']]

The commands would be
    
    ['!insert', <insert_where>, <template>]
    insert_where = "before" || "after"
    [!delete],
    ['!replace', <template>]


    
    