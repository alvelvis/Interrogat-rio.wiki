The query criteria are coded inside [/cgi-bin/interrogar_UD.py](https://github.com/alvelvis/Interrogat-rio/blob/master/cgi-bin/interrogar_UD.py). Their descriptions, as exhibited in the Interrogatório homepage, are written in [/interrogar-ud/criterios.txt](https://github.com/alvelvis/Interrogat-rio/blob/master/interrogar-ud/criterios.txt) and you can adjust the max number of criteria an user can pick by changing the file [/interrogar-ud/max_crit.txt](https://github.com/alvelvis/Interrogat-rio/blob/master/interrogar-ud/max_crit.txt).

* 1) Regex

The first criteria stands for common [regular expression](https://en.wikipedia.org/wiki/Regular_expression).
Given that, in .conllu files, each token is separated by new line characters ("\n"), and each column by tab characters ("\t"), you can search for any token and any column in a sentence by using regular expressions.

* 2) Absence of B child of A

The second criteria looks for a given token with the value A in the Xth column which does not have a token with the value B in its Yth column. See the examples on the sidebar to have a glimpse on when it can be a useful criteria.

* 3) Independent Regexes

The third criteria makes you able to check for the trueness or falseness of different regular expressions in the same sentence.

* 4) Parents and children

The fourth criteria looks for relations between two tokens in a sentence.

See the next page, [Query results](Query-results), to know what you are able to do once you make a query.