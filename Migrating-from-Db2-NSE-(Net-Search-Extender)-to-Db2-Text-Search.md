**# Objective**

 This documentation has the objective to help you to migrate from Db2 NSE (Net Search Extender) to Text Search, via a Test Case I created.

 This won't cover capacity planning, for example. That is crucial in most production systems.

 So, reference to this documentation to create your own test migration and migration script before apply to production. 

**# Introduction**

Db2 NSE (Net Search Extender) and Text Search are features that makes the database available for text searching.

Db2 NSE is deprecated since version 10.1 and it was discontinued in v11.5:

_**Deprecated functionality in Version 10.1**_
_https://www.ibm.com/support/knowledgecenter/en/SSEPGG_10.1.0/com.ibm.db2.luw.wn.doc/doc/c0023496.html_

_**Discontinued functionality in Version 11.5**_
_https://www.ibm.com/support/knowledgecenter/en/SSEPGG_11.5.0/com.ibm.db2.luw.wn.doc/doc/c0023234.html_


Text Search is a feature that is bundled with Db2 Server product.

You can use the Text Search integrated to the Db2 Server or you may want to have a Text Search Stand Alone server.

More information about the Text Search you find here:

_**Db2 Text Search**_
_https://www.ibm.com/support/knowledgecenter/en/SSEPGG_11.5.0/com.ibm.db2.luw.admin.ts.doc/doc/c0051296.html_


So, if you make use of NSE and are planning to upgrade to Db2 v11.5, you must migrate to Text Search

**# Differences about the NSE and Text Search**

 Next Search Extender is like a plugin that you installs in the Db2 Server.

 Text Search is bundled with the product or may be installed in a separated sever if desired, as already mentioned.

 In the documentation bellow you will find the functionally comparison between those:

_**Db2 Text Search and Net Search Extender comparison** https://www.ibm.com/support/knowledgecenter/SSEPGG_11.5.0/com.ibm.db2.luw.admin.ts.doc/doc/c0052757.html_

 Another point is that the prefixes to administrative commands are different on each tool as bellow:

 db2ts - prefixes for the Text Search tool. Example: _db2ts "start for text"_
 db2text - prefixes for the Net Search Extender tool. Example: _db2text start_

 Also, the queries my have different operators, so you may need to change your application. For example:

Net Search <br>
  _SELECT AUTHOR, TITLE FROM DB2EXT.TEXTTAB WHERE CONTAINS(COMMENT, '"author" | "pulitzer" & "book"') = 1_


Text Search <br>
  _SELECT AUTHOR, TITLE FROM DB2EXT.TEXTTAB WHERE CONTAINS(COMMENT, 'author || pulitzer && book') = 1_ 


vwvrevrevr
