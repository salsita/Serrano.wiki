This is really just a very quick sketch-up to point out, which features are missing in serrano and are needed so that we can completely mimick magneto scripts. Time was, however, very tense and so these features were unfinished...


1. cleanupSel() (used in magneto several times, in scraping units I just ignored it)
2. (custom jQuery function) .textLB (also quite useful). Since "~" is practically an unused shortcut, I suggest using it here. So ["~.sth"] would translate by simplifier.js into `[["$.sth"], [">!textLB"]]`.
3. parseFacebookUntilBlock() (used not only for facebook.com)
(both these functions a believe deserve some renaming because the names are not very descriptive IMO)
These functions were used for parsing a date plus to replace whitespaces with characters, etc.


4. very often we need to join strings from many different locations and now it's very painful.


  `[["!interpretArray", [["!getVal", "val1"], ["!constant", "world"], ["!getVal", "!"]]], [">!join", "']]`


Plus I suggest to improve a little the consistency and to promote maybe-monad behavior, i.e. to allow running commands on objects that returned invalid values /undefined/, sothat it would only propagate this invalid value instead of throwing an exception. (already fixed for !at and !match)