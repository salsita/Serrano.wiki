The Serrano public API is split into several modules

## Logging
This module represents the logging module for serrano. 
It provides two functions: config and log. Config function takes one optional argument - the configuration of the module. When no argument is supplied, the current configuration of the logging service is returned.  

    void config(<config>); // configures the the logger
    <config> config(); // returns the current configuration
    void log(<message>); // logs the given message

    message = can be any type, but ideally should inherit from Error.

    // config object can have one, or more of these properties
    config = { 
      environment: <string>['production'] either 'production' or 'testing'
      logEmptyElements: <bool>[true]
      logUnresolvedTemplateVariables: <bool>[true]
      console: <bool>[false] whether should output logs to console
      logglyToken: <string|bool>[false]  loggly authentification token
    }

## Document
All these functions have something to do with the scraping document: loading/unloading of the document and fetching the right scraping unit according to the given URI. 

    void load(<global-document>);
    void unload();
    <rules> getRules(<uri>); 

## Engine
The engine part provides only one function. This function takes a scraping unit as an argument
and returns The scraped object. This function must be executed within the window context so that it has access to DOM.  

    // sets the rules object for further scraping 
    // and action execution
    void setRules(<rules>); 

    Promise serrano.engine.scrape(scr_name); // scrapes the unit called scr_name
    Promise serrano.engine.scrape(); // scrapes the unit (only if the unit is one and is unnamed)
    
    void serrano.engine.exec(act_name); // executes action called act_name
    void serrano.engine.exec(act_name); // executes action (only if the unit is one and is unnamed)

    // TODO??? not sure if put it under testing or engine
    Promise scrapeUnit(<unit>); // scrapes the given unit. Used inside serrano.engine.scrape();

## Testing
This module is used for testing purposes *exclusively* - for further serrano engine developers.
In real world, it does not have any practical use.
 
    <result> scrapeDirective(<scraping-directive>, <context>, <implicit-argument>);
    
---

## Demo
   This doc is dynamically changing and is not mature yet. A brief demo can be found [here](https://github.com/salsita/Serrano/wiki/(draft)-Global-document#example-usage).
   