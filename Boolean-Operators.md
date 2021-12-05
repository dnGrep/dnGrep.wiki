When "the Boolean operators" search option is checked, you can add use 'AND' or 'OR' between multiple search patterns in the "Search for" box. This will combine different searches on the same line or in the same file in one operation.

When using multiple Boolean operators, they must be the same: you cannot use both ANDs and ORs in one search. \
The AND and OR operators are not case sensitive, and must be separated from the search pattern by a single space. \
Additional spaces become part of the search pattern.
  
dnGrep will run each search pattern, and combine the results. \
If two matches overlap, they will be joined into a single match.
 
If the search type was "Text" you will be able to also use the Replace function. \
However, Replace is not enabled for Regex searches with Boolean operators. \
Regex Replace is far more complicated with many special cases, and is not suitable for the combined result sets.


![](https://github.com/dnGrep/dnGrep/wiki/Images/bolean-operators.png)
