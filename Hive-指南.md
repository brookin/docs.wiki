
# hivemall

UDF manual

https://github.com/apache/incubator-hivemall/blob/master/resources/ddl/define-all.hive

snippet

```
drop temporary function if exists tokenize;
create temporary function tokenize as 'hivemall.tools.text.TokenizeUDF';
```

function API

https://api-docs.treasuredata.com/en/tools/hive/hivemall_reference/#tokenize

snippet

```
Signature

   tokenize(string englishText [, boolean toLowerCase])

Description

   TOKENIZE returns the words in an array.
```