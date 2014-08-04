## Page rules
Now when we have defined both scraping units (objects associated with an actual page) and actions(named instructions associated with a page), we can bundle those two together and create a larger object of all instructions associated with a given page. We that a _rules_ object and it has the following syntax:

    rules = {
      scraping: <scraping-unit-or-object>,
      actions: <action-directive-or-object>
    };

    scraping-unit-or-object = <scraping-unit> || {
      <string>: <scraping-unit>, ...
    }
    

    action-directive-or-object = <action-directive> || {
      <string>: <scraping-unit>, ...
    }

## TODO


