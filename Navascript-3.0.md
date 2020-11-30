### Status 
Proposal for change

# Introduction
After many many years of loyal service it is time to send the old Navascript XML scripts for retirement.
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
  ?[/Binary/ExpireValue] : [/Binary/ExpireValue],
  ?[/Binary/DefaultExpire] || ?[/Binary/SomeOtherValue] : [/Binary/DefaultExpire],
  60;

var Bucket=
  ?[/Binary/Bucket] && !IsEmpty( [/Binary/Bucket] ): [/Binary/Bucket],
  'REPL';

[/Tenant/Name] == 'KNVB' : {
   // example conditional block for KNVB
},
[/Tenant/Name] == 'KNKV' : {
   // example conditional block for KNKV
},{
  // default block
}

map sqlquery {
   ?[/TransactionContext/TransactionContext]: $transactionContext=[/TransactionContext/TransactionContext];
   !?[/TransactionContext/TransactionContext]: $datasource='sportlinkernel';

   var DocumentIdCondition=
      ?[/Binary/DocumentId] && !IsEmpty( [/Binary/DocumentId] ): ' AND documentid = ?',
      '';

   var ObjectIdCondition=
      ?[/Binary/ObjectId] && !IsEmpty( [/Binary/ObjectId] ): ' AND TO_CHAR( objectid ) = TO_CHAR( ? )',
      '';

   var ObjectTypeCondition=
      ?[/Binary/ObjectType] AND !IsEmpty( [/Binary/ObjectType] ): ' AND TO_CHAR( objecttype ) = TO_CHAR( ? )',
      '';

   var HashCondition=
       ?[/Binary/Hash] AND !IsEmpty( [/Binary/Hash] ): ' AND TO_CHAR( hash ) = TO_CHAR( ? )',
       '';

   var Query:=
       SELECT hash, documentid
                FROM   document
                WHERE  1 = 1;

   $query(type=sql)=
      [/@Query] + '\n' + [/@DocumentIdCondition] + '\n' + [/@HashCondition] + '\n' + 
      [/@ObjectIdCondition] + '\n' + [/@ObjectTypeCondition];

   !IsEmpty( [/@DocumentIdCondition] ): $addParameter=[/Binary/DocumentId];
   !IsEmpty( [/@HashCondition] ): $addParameter=[/Binary/Hash];
   !IsEmpty( [/@ObjectIdCondition] ): $addParameter=[/Binary/ObjectId];
   !IsEmpty( [/@ObjectTypeCondition] ): $addParameter=[/Binary/ObjectType];

   var Hash= $rowCount != 0: $columnValue('hash'), null;

   var DocumentId= $rowCount != 0: $columnValue('documentid'), null;

   var BinstoreURL=!IsEmpty( [/@Hash] ): 
        GetBinaryFromStore( 'binstore', [/@Bucket], [/@Hash], [/@ExpireValue] ), null;

   var Binary=!IsEmpty( [/@BinstoreURL] ): ToBinaryFromUrl( [/@BinstoreURL] ), null; 

   message Binary {
         property DocumentId(type=integer,direction=out)=[/@DocumentId];
         property Hash(type=string,direction=out)=[/@Hash];
         property Data(type=binary)=[/@Binary];
         property BinstoreURL(type=string)=[/@BinstoreURL];
   }
   
   // Use resultset from sqlquery to map to array message
   message BinaryResults {
      $resultSet {
         property DocumentId(type=integer,direction=out)=$columnValue('documentid');
         property Hash(type=string,direction=out)=$columnValue('hash');
         property Data(type=binary)=$columnValue('data');
     }
   }

}
```

## Response
```json
{
"Binary" :  { "DocumentId" : 87832, "Hash" : "A67BF8C", "Data" : "jkhw3nx123nxi232", "BinstoreURL" : "http://www.binstore/3432423" },
"BinaryResults" : [ { "DocumentId" : 87832, "Hash" : "A67BF8C", "Data" : "jkhw3nx123nxi232" } ] 
}
```

# Explaining the new language

The language has a few fixed keywords: 
```
var, map, message, property
```

The language supports a dynamic library of so called adapters. An adapter is instantiated using the `map` keyword. An adapter has properties that can be set and read. Adapter properties are read by the `$` prefix: `$columnValue('somecolumn')`. The `$` symbol allows access to the current adapter context (see below). It is also possible to access a "parent adapter" context by using `$../` to access one parent up or `$../..` to access the parent of the parent etc.

It has three types for assignment:
1. Assignment of a var, a property or an adapter "property" using `=`: the assignment is followed by a CONDITIONAL EXPRESSION LIST (see below)
1. Assignment of a var, a property or an adapter "property" using `:=`: the assignment is followed by a STRING CONSTANT
1. Assignment of an adapter property to a message. The property MUST be a list or an array.

Every statement in the new language can be prefix with a so called conditional expression which has the form:
```
[CONDITIONAL EXPRESSION]":"([STATEMENT";"|[CONTEXT])
```
A CONDITIONAL EXPRESSION is a familiar NAVAJO EXPRESSION that evaluates to true or false.

A STATEMENT can be one of the following:
* Setting a variable (a `param` in Navascript XML): `var [NAME]=[CONDITIONAL EXPRESSION LIST]`
* Creating a property with a value (can ONLY happen within a message context): `property [NAME]([ATTRIBUTES])=[CONDITIONAL EXPRESSION LIST]`
* Setting a property of an adapter: `$[ADAPTER PROPERTY]=[CONDITIONAL EXPRESSION LIST]`

A CONTEXT can be one of the following:
* Top level script context.
* A message: `message [NAME]([ATTRIBUTES])"{"[CONTEXT]"}" `
* An instance of an adapter: `map [ADAPTER NAME]([ATTRIBUTES])"{"[CONTEXT]"}"`
* Result of a 'getter' that returns an array or a list of adapters to a message. This creates new adapter contexts. 
```
message [NAME]([ATTRIBUTES)]"{"
   $[ADAPTER PROPERTY]"{"[CONTEXT]"}"
   "}"
```

A CONDITIONAL EXPRESSION LIST has the following form:
```
([CONDITIONAL EXPRESSION]":"[NAVAJO EXPRESSION]",")*[NAVAJO EXPRESSION]
```

A NAVAJO EXPRESSION is identical to the current syntax of Navajo Expression with the exception of:
* `AND` -> `&&`
* `OR` -> `||`

# The Navascript XML version of the Example Script

```xml
<?xml version="1.0" encoding="UTF-8"?>
<navascript author="Arjen Schoneveld" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="http://www.navajo.nl/schemas/navascript.xsd">

        <!-- INPUT -->
        <!-- /Binary/DocumentId or /Binary/ObjectId /Binary/ObjectType or /Binary/Hash -->
        <param name="ExpireValue">
                <expression condition="?[/Binary/ExpireValue]" value="[/Binary/ExpireValue]" />
                <expression value="60" />
        </param>
        <param name="Bucket">
                <expression condition="?[/Binary/Bucket] AND !IsEmpty( [/Binary/Bucket] )" value="[/Binary/Bucket]" />
                <expression value="'REPL'" />
        </param>

        <!-- Query the hash (again) by using possible extra parameters -->
        <!-- Than query from the binarystore -->
        <map.sqlquery>
                <sqlquery.transactionContext condition="?[/TransactionContext/TransactionContext]" value="[/TransactionContext/TransactionContext]" />
                <sqlquery.datasource condition="!?[/TransactionContext/TransactionContext]" value="'sportlinkkernel'" />

                <param name="DocumentIdCondition">
                        <expression condition="?[/Binary/DocumentId] AND !IsEmpty( [/Binary/DocumentId] )">
                                AND documentid = ?
                        </expression>
                        <expression value="''" />
                </param>
                <param name="ObjectIdCondition">
                        <expression condition="?[/Binary/ObjectId] AND !IsEmpty( [/Binary/ObjectId] )">
                                AND TO_CHAR( objectid ) = TO_CHAR( ? )
                        </expression>
                        <expression value="''" />
                </param>
                <param name="ObjectTypeCondition">
                        <expression condition="?[/Binary/ObjectType] AND !IsEmpty( [/Binary/ObjectType] )">
                                AND TO_CHAR( objecttype ) = TO_CHAR( ? )
                        </expression>
                        <expression value="''" />
                </param>
                <param name="HashCondition">
                        <expression condition="?[/Binary/Hash] AND !IsEmpty( [/Binary/Hash] )">
                                AND TO_CHAR( hash ) = TO_CHAR( ? )
                        </expression>
                        <expression value="''" />
                </param>

                <param name="Query">
                        <expression xml:space="preserve">
                SELECT hash, documentid
                FROM   document
                WHERE  1 = 1
            </expression>
                </param>

                <sqlquery.query value="[/@Query] + '\n' + [/@DocumentIdCondition] + '\n' + [/@HashCondition] + '\n' + [/@ObjectIdCondition] + '\n' + [/@ObjectTypeCondition]" />
                <sqlquery.addParameter condition="!IsEmpty( [/@DocumentIdCondition] )" value="[/Binary/DocumentId]" />
                <sqlquery.addParameter condition="!IsEmpty( [/@HashCondition] )" value="[/Binary/Hash]" />
                <sqlquery.addParameter condition="!IsEmpty( [/@ObjectIdCondition] )" value="[/Binary/ObjectId]" />
                <sqlquery.addParameter condition="!IsEmpty( [/@ObjectTypeCondition] )" value="[/Binary/ObjectType]" />

                <param name="Hash">
                        <expression condition="$rowCount != 0" value="$columnValue('hash')" />
                        <expression value="null" />
                </param>

                <param name="DocumentId">
                        <expression condition="$rowCount != 0" value="$columnValue('documentid')" />
                        <expression value="null" />
                </param>

                <!-- Get the binary/url -->
                <param name="BinstoreURL">
                        <expression condition="!IsEmpty( [/@Hash] )" value="GetBinaryFromStore( 'binstore', [/@Bucket], [/@Hash], [/@ExpireValue] )" />
                        <expression value="null" />
                </param>

                <param name="Binary">
                        <expression condition="!IsEmpty( [/@BinstoreURL] )" value="ToBinaryFromUrl( [/@BinstoreURL] )" />
                        <expression value="null" />
                </param>

                <message name="Binary">
                        <property name="DocumentId" type="integer" direction="out">
                                <expression value="[/@DocumentId]" />
                        </property>
                        <property name="Hash" type="string" direction="out">
                                <expression condition="[/@Binary] != null" value="[/@Hash]" />
                                <expression value="null"/>
                        </property>
                        <property name="Data" type="binary" direction="out">
                                <expression value="[/@Binary]" />
                        </property>
                        <property name="BinstoreURL" type="string" direction="out" subtype="uri=true">
                                <expression condition="[/@Binary] != null" value="[/@BinstoreURL]" />
                                <expression value="null"/>
                        </property>
                </message>

        </map.sqlquery>
</navascript>
```

# Feeback from Roelof

```
feedback Navajo 3.0

- What about the IDE? It is maybe as important as the language:
 - refactoring
 - code hopping
 - syntax highlighting
 - folding/expanding
 - auto code completion
 - auto formatting (really nice!)
 - linter
 - compile-errors while you write
- Conversion tool between old and new would really help!
- Dynamic attributes of properties? (for example whether it is 'in' or 'out')
- What about property with type="selection"?

- replace (CONDITIONAL:NAVAJOEXPRESSION,)*NAVAJOEXPRESSION
 - if (CONDITIONAL) {NAVAJOEXPRESSION} else  // *
   {NAVAJOEXPRESSION}
- replace '$' with 'this' or 'self'?


// var ExpireValue=
//   ?[/Binary/ExpireValue] -> [/Binary/ExpireValue],
//   ?[/Binary/DefaultExpire] || ?[/Binary/SomeOtherValue] -> [/Binary/DefaultExpire],
//   60;


var ExpireValue = 
 if ?[/Binary/ExpireValue] {
   [/Binary/ExpireValue]
 } else if ?[/Binary/DefaultExpire] || ?[/Binary/SomeOtherValue] {
   [/Binary/DefaultExpire]
 } else {
   60
 }

// var Bucket=
//   ?[/Binary/Bucket] && !IsEmpty( [/Binary/Bucket] ): [/Binary/Bucket],
//   'REPL';
var Bucket =
 if ?[/Binary/Bucket] && !IsEmpty([/Binary/Bucket]) {
   [/Binary/Bucket]
 } else {
   'REPL'
 }

// map sqlquery {
//    ?[/TransactionContext/TransactionContext]: $transactionContext=[/TransactionContext/TransactionContext];
//    !?[/TransactionContext/TransactionContext]: $datasource='sportlinkernel';

// use dot for autocompletion?
map.sqlquery 
 if ?[/TransactionContext/TransactionContext] { 
   $transactionContext = [/TransactionContext/TransactionContext]
 },
 if !?[/TransactionContext/TransactionContext] {
   $datasource = 'sportlinkkernel'
 }
 {
   // var DocumentIdCondition=
   //    ?[/Binary/DocumentId] && !IsEmpty( [/Binary/DocumentId] ): ' AND documentid = ?',
   //    '';
   var DocumentIdCondition = 
     if ?[/Binary/DocumentId] && !IsEmpty([/Binary/DocumentId]) {
       ' AND documentid = ?'
     } else {
       ''
     }

     // var ObjectIdCondition=
     //    ?[/Binary/ObjectId] && !IsEmpty( [/Binary/ObjectId] ): ' AND TO_CHAR( objectid ) = TO_CHAR( ? )',
     //    '';
     // 
     // var ObjectTypeCondition=
     //    ?[/Binary/ObjectType] AND !IsEmpty( [/Binary/ObjectType] ): ' AND TO_CHAR( objecttype ) = TO_CHAR( ? )',
     //    '';
     // 
     // var HashCondition=
     //     ?[/Binary/Hash] AND !IsEmpty( [/Binary/Hash] ): ' AND TO_CHAR( hash ) = TO_CHAR( ? )',
     //     '';

     // why the := notation?
     var Query :=
         SELECT hash, documentid
                  FROM   document
                  WHERE  1 = 1;


     $query=
        [/@Query] + '\n' + [/@DocumentIdCondition] + '\n' + [/@HashCondition] + '\n' + 
        [/@ObjectIdCondition] + '\n' + [/@ObjectTypeCondition];

     if !IsEmpty([/@DocumentIdCondition]) {
       $addParameter = [/Binary/DocumentId]
     }
     if !IsEmpty([/@HashCondition]) {
       $addParameter = [/Binary/Hash]
     }
     // !IsEmpty( [/@DocumentIdCondition] ): $addParameter=[/Binary/DocumentId];
     // !IsEmpty( [/@HashCondition] ): $addParameter=[/Binary/Hash];
     // !IsEmpty( [/@ObjectIdCondition] ): $addParameter=[/Binary/ObjectId];
     // !IsEmpty( [/@ObjectTypeCondition] ): $addParameter=[/Binary/ObjectType];

     var Hash = if $rowCount != 0 {
       $columnValue('hash')
     } else {
       null
     }

     // var DocumentId= $rowCount != 0: $columnValue('documentid'), null;
     // 
     // var BinstoreURL=!IsEmpty( [/@Hash] ): 
     //      GetBinaryFromStore( 'binstore', [/@Bucket], [/@Hash], [/@ExpireValue] ), null;
     // 
     // var Binary=!IsEmpty( [/@BinstoreURL] ): ToBinaryFromUrl( [/@BinstoreURL] ), null; 

     // message Binary {
     //       property DocumentId(type=integer,direction=out)=[/@DocumentId];
     //       property Hash(type=string,direction=out)=[/@Hash];
     //       property Data(type=binary)=[/@Binary];
     //       property BinstoreURL(type=string)=[/@BinstoreURL];
     // }

     // omit message and property keywords?
     "Binary" {
       integer out "DocumentId" = [/@DocumentId]
       string out "Hash" = [/@Hash]
       binary "Data" = [/@Binary]
       string "BinstoreURL" = [/@BinstoreURL]
     }

     // Use resultset from sqlquery to map to array message
     // message BinaryResults {
     //    $resultSet {
     //       property DocumentId(type=integer,direction=out)=$columnValue('documentid');
     //       property Hash(type=string,direction=out)=$columnValue('hash');
     //       property Data(type=binary)=$columnValue('data');
     //   }
     // }
     message array "BinaryResults" {
       $resultSet {
         property integer out "DocumentId" = $columnValue('documentid')
         property string out "Hash" = $columnValue('hash')
         property binary "Data" = $columnValue('data')
       }
     }

 }





}
```

# Feedback Stefan

Some has already been discussed and is in the example and not to repeat Roelof.

* Might wanna make var's block scoped and not script scoped. This is to avoid accidently overrides. Maybe possible const keyword?
* Extra type information so we have better autocompletion/highlighting. Example is type = Mongo/Sql.
* For completion in the IDE might wanna look into LSP.
