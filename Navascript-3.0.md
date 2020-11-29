# Introduction
After many many years of faithful use it is time to send the old Navascript XML scripts for retirement.
It has and still works pretty well. However, besides the sometimes annoying XML syntax to write code, it is too easy to create typo's that can only be discovered at runtime. The reason why this has not been a major issue up till now is due to the fact that script development supports very fast and standalone dev/test cycles. Developing a script goes hand-in-hand with testing as opposed to test first.

I would like to introduce a new version of the Navascript language that is more based on standard language constructs. The idea behind this language is that is fully forward-, and backwards- compatible with Navascript XML modulo the syntax (...).

# Example Navascript 3.0 script

## Request
```json
  {"Binary" : { "ExpireValue" : 56, "DocumentId" : 87832 } }
```

## The script

```javascript
var ExpireValue=
  ?[/Binary/ExpireValue]: [/Binary/ExpireValue],
  ?[/Binary/DefaultExpire] || ?[/Binary/SomeOtherValue] : [/Binary/DefaultExpire],
  60;

var Bucket=
  ?[/Binary/Bucket] && !IsEmpty( [/Binary/Bucket] ): [/Binary/Bucket],
  'REPL';

map sqlquery {
   ?[/TransactionContext/TransactionContext]: sqlquery.transactionContext=[/TransactionContext/TransactionContext];
   !?[/TransactionContext/TransactionContext]: sqlquery.datasource='sportlinkernel';

   var DocumentIdCondition=
      ?[/Binary/DocumentId] && !IsEmpty( [/Binary/DocumentId] ): 'AND documentid = ?',
      '';

   sqlquery.query=
      [/@Query] + '\n' + [/@DocumentIdCondition] + '\n' + [/@HashCondition] + '\n' + [/@ObjectIdCondition] + '\n' + [/@ObjectTypeCondition];

   !IsEmpty( [/@DocumentIdCondition] ): sqlquery.addParameter=[/Binary/DocumentId];

   var SomeConstant:=   // := is used to assign a string constant.
     This is by default a string constant;

   message Results {
      sqlquery.resultset {
         property DocumentId(type=integer,direction=out)=[/@DocumentId];
         property Hash(type=string,direction=out)=[/@Hash];
      }
   }
}
```

# Response
```json
{ "Results" : [ { "DocumentId" : 87832, "Hash" : "A67BF8C" } ] }
```
