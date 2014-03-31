Search plugin provides an easy interface to perform data search across Handsontable.

First thing you should do, is enabling the plugin by setting the <code>search</code> option to <code>true</code>. When enabled, <code>searchPlugin</code> exposes a new method <code>query(queryStr)</code>, where <code>queryStr</code> is a string to find within the table. By default, the search is case insensitive.

###<code>query()</code> method
<code>query</code> method does 2 things. First of all, it returns an array of search results. Every element is an objects containing 3 properties:
 <ul>
     <li><code>row</code> &ndash; index of the row where the value has been found</li>
     <li><code>col</code> &ndash; index of the column where the value has been found</li>
     <li><code>data</code>&ndash; the value that has been found</li>
 </ul>
The second thing <code>query</code> dose is setting the <code>isSearchResult</code> property for each cell. If a cell is in search results, then its <code>isSearchResult</code> is set to <code>true</code>, otherwise the property is set to <code>false</code>.

All you have to do now, is use the <code>query()</code> method inside search input listener and you're done.

[See demo]()
###Search result class
By default <code>searchPlugin</code> adds <code>htSearchResult</code> class to every cell which <code>isSearchResult</code> property is <code>true</code>. You can change this class using <code>searchResultClass</code> option. 

[See demo]()

If you want to change the result class globally (for all Handsontable instances on the page), you can use <code>Handsontable.Search.setDefaultSearchResultClass(className)</code> method.
###Custom <code>queryMethod</code>
###Custom result callback