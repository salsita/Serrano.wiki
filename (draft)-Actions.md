## Second solution
In this case I believe we do not need to split serrano into serrano.scraper and serrano.actions.
We use serrano rules and the demo looks like this:

Set-up phase:

    var serrano = require('./serrano');
    var publicCtx = { template = {name: 'John'}; }; 
    var actions_unit = <act-unit>;

Now let's compare:
    serrano.engine.exec(actions_unit, 'posli_mail', publicCtx);
    serrano.engine.exec(actions_unit, ['akce1', akce2], publicCtx)

vs

    serrano.engine.setAction(actions_unit);
    serrano.engine.setContext(publicCtx);
    serrano.engine.exec('posli_mail');
    serrano.engine.exec(['akce1', 'akce2'])
    

### Commands
We need to add commands 'insert', 'delete' and 'replace'. 
Scraping instructions would look like this:

    [['$.myClass'],['>!insert', 'before', '{{name}}']]

The commands would be
    
    ['!insert', <insert_where>, <template>]
    insert_where = "before" || "after"
    [!delete],
    ['!replace', <template>]


    
    