# Example Navascript 3.0 script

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

   var:DocumentIdCondition=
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
