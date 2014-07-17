The Serrano public API is split into several modules

## Logging
This module represents the logging module for serrano. 
It provides two functions: config and log. Config function takes one optional argument - the configuration of the module. When no argument is supplied, the current configuration of the logging service is returned.  

    config(<config>);
    log(<message>);

    message = can be any type, but ideally should inherit from Error.

    // config object can have one, or more of these properties
    config = { 
      environment: <string> either 'production' or 'testing'
      console: <bool> whether should output logs to console
      logglyToken: <string|null>  loggly authentification token
    }

## Document
All these functions have something to do with the scraping document: loading/unloading of the document and fetching the right scraping unit according to the given URI. 

    load(<scraping-document>);
    unload();
    getUnit(<uri>);

## Engine
The engine part provides only one function. This function takes a scraping unit as an argument
and returns The scraped object. This function must be executed within the window context so that it has access to DOM.  

    scrapeUnit(<unit>);

## Testing
This module is used for testing purposes *exclusively* - when one wants to ru nindividual scraping directives.
In real world it does not have any practical use.
 
    scrapeDirective(<scraping-directive>, <context>, <implicit-argument>);

## Utils
    getSecondLevelDomain(url);
---

## Demo

    var serrano = require('./serrano');

    // configure the logging module
    serrano.logging.config({environment: 'testing', console: true});

    serrano.document.load(<scraping-document>);

    var uri = window.document.location.href;
    var unit = document.getUnit(uri);
    
    var result = serrano.engine.scrapeUnit(unit);