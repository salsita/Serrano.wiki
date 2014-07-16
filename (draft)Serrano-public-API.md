The Serrano public API is split into several parts

## Logging
- config
- log

## Document
getHashTable()
load(<scraping-document>)
unload()
getUnit(<uri>)
## Engine
scrapeUnit(<unit>)
## Testing
scrapeDirective()
## Utils
getSecondLevelDomain(url)
---
## Demo

    var serrano = require('./serrano');

    // configure the logging module
    serrano.logging.config({environment: 'testing', console: true});

    serrano.document.load(<scraping-document>);

    var uri = window.document.location.href;
    var unit = document.getUnit(uri);
    
    var result = serrano.engine.scrapeUnit(unit);