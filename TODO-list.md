This is really just a very quick sketch-up to point out, what serrano needs to be able to completely replace magneto.


- cleanupSel() (used in magneto several times, in scraping units ignored)
- .textLB (detto)
- parseFacebookUntilBlock() (used not only for facebook.com)
(both these functions a believe deserve some renaming because the names are not very descriptive IMO)

- then, very often we need to join strings from many different locations and now it's very painful.

    [["!interpretArray", [["!getVal", "val1"], ["!constant", "world"], ["!getVal", "!"]]], [">!join", "']]

