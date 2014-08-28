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

    Promise<scraping-result> serrano.engine.scrape(scr_name); // scrapes the unit called scr_name
    Promise<scraping-result> serrano.engine.scrape(); // scrapes the unit (only if the unit is one and is unnamed)
    
    void serrano.engine.exec(act_name); // executes action called act_name
    void serrano.engine.exec(); // executes action (only if the unit is one and is unnamed)
## Utils
Functions in this module are not a part of the primary public API, but are used internally. 
In the past they were a part of the primary API and one may find them useful...
They operate on a lower level, so they allow you to run individual instructions/actions and scraping units 

    <result> interpret(<scraping-directive>, <context>, <implicit-argument>);
    Promise<scraping-result> scrapeUnit(<unit>);
    
    
---

## Demo
Quick example:

    var serrano = require('serrano');
    serrano.logging.config({console: true}); // evererything will be logged into the console
    serrano.document.load(<global-document>);
    
    // find the corresponding rules object that matches given uri
    var rules = serrano.document.getRules(window.document.location.href);
    // now we have the rules, let's run them
    serrano.engine.setRules(rules)
    // 1. we can execute actions
    // 1.1 named actions
    serrano.engine.exec(<some_action_name>);
    // 1.2 unnamed actions
    serrano.engine.exec()
    // 2. also we can run certain units
    // 2.1 named units
    serrano.engine.scrape(<some_unit_name>);
    // 2.2 unnamed units
    serrano.engine.scrape();
 

For very short (50-100 lines of code) and intructive real-life examples check out the browser extensions in the Serrano repository.   