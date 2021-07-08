### Status 
Available in branches: sendratosports and _fb_navajo_issue_537

# Introduction
After many many years of loyal service it is time to send the old Navascript XML scripts for retirement.
It has and still works pretty well. However, besides the sometimes annoying XML syntax to write code, it is too easy to create typo's that can only be discovered at runtime. The reason why this has not been a major issue up till now is due to the fact that script development supports very fast and standalone dev/test cycles. Developing a script goes hand-in-hand with testing as opposed to test first.

I would like to introduce a new version of the Navascript language that is more based on standard language constructs. The idea behind this language is that is fully forward-, and backwards- compatible with Navascript XML modulo the syntax (...).

A major advantage of moving forward to this new Navascript language is the "easier" support for creating an IDE, using e.g. a language server in VSC, that support code highlighting and code completion. Code completion would use the loaded adapters and loaded functions. Hence, this means that it will no longer be needed to support a very cumbersome XSD. Support for Navajo Expression language will also be included that will result in syntax error highlighting as well. All these features will drastically minimise "develop time" errors.

# Example Navascript 3.0 script

## Request
```json
  {"Binary" : { "ExpireValue" : 56, "DocumentId" : 87832 } }
```

## The script

```javascript
include constants/Globals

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

   var Query=
       'SELECT hash, documentid
                FROM   document
                WHERE  1 = 1';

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
# Thoughts about if/else
It has been suggested to use if/else keywords including {} to indicate the expression blocks. Personally I am not in favor of this because in normal programming languages if/else is used to conditionally program full program blocks. In the case of Navascript it is ONLY used to conditionally evaluate an expression (behind the ":" character). Hence, using full fledged "{}" blocks seems too verbose to me. But I realise that it is a matter of taste.
**Update 13/12/2020**
Having experimented a bit with generating NS3 from Navascript, I find myself changing my mind about this:
```javascript
property "FirstUse" (length:4,type:boolean,direction:out) = 
				if StringFunction( 'matches', StringField($token, ':', 3), 'KNVB-DISTRICT-.*$') then $firstTimeUse
				else  false;
```

# Assignments
For assignments the most natural symbol to use is "=". Idea is to use this for assignments where the LHS is a (conditional) expression. Since we conveniently make use in Navascript of "string constants" instead of expression, I propose to use the symbol ":" for those assignments where the LHS is a string constant.

# Parameters
Maps/adapters can have parameters, fields as well. But also messages and properties. Propose to use a parentheses for parameters:
```javascript
property "DaysLeft" (length:12,type:integer,direction:out) = $daysBeforeExpiration;
```
or
```javascript
map.authenticate() {

		$username(value=[/Authenticate/Username]);
		$password(value=[/Authenticate/Password]);
```

# Thoughts about loops
Loop should be implicit in the language like it currently is. There are 4 types of loops:

* Looping over List type field from as a getter from an adapter. This construction is done by using a `<map ref="$field">` or `<map.field>`.
* Looping over an array message from the indoc. This construction is done by using a `<map ref="[/Array]">` or `<map.arraymessage>`. The first method is preferred.
* Looping over the values of a selection property. This can be achieved by `<map ref="[/SomeMessage/SomeSelectionProperty]">`.
* Looping over an array message from an outdoc. This construction is supported by a `<map.joinmessage>`.

The only "problematic" loop is the outdoc. In general, there is currently not a language supported way to access outdoc data. This can only be achieved by resorting to functions or adapters. On the other hand, accessing outdoc properties can also be considered bad practice, because it prevents a streaming definition of a script. 

# Explaining the new language

The language has a few fixed keywords: 
```
var, map, message, property, include
```

The language supports a dynamic library of so called adapters. An adapter is instantiated using the `map` keyword. An adapter has properties that can be set and read. Adapter properties are read by the `$` prefix: `$columnValue('somecolumn')`. The `$` symbol allows access to the current adapter context (see below). It is also possible to access a "parent adapter" context by using `$../` to access one parent up or `$../..` to access the parent of the parent etc.

It has three types for assignment:
1. Assignment of a var, a property or an adapter "property" using `=`: the assignment is followed by a CONDITIONAL EXPRESSION LIST (see below)
1. Assignment of a var, a property or an adapter "property" using `:`: the assignment is followed by a STRING CONSTANT
1. Assignment of an adapter property to a message. The property MUST be a list or an array.

Every statement in the new language can be prefix with a so called conditional expression which has the form:
```
"if"[CONDITIONAL EXPRESSION]"then"([STATEMENT";"|[CONTEXT])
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

# BNF notation

```bnf
<navascript> ::= [<validations>][<body>]

<body> ::= {[<include>][<message>][<var>][<break>][<map>]}

<inner_body> ::= {[<property>][<operation_or_setter>|[<body>]}

<validations> ::= "validations "{" {<check>} "}"

<check> ::= "check" "(" "condition" <literal_or_expression> "," "code" <literal_or_expression> "," "description" <literal_or_expression> ")"

<literal_or_expression> ::= [":"<string literal>|"="<expression>]

<include> ::= [<conditional>] "include" <script_name> ";"

<break> ::= [<conditional>] "break" ["(" "conditionId" <literal_or_expression> "conditionDescription" <literal_or_expression> ")"]

<conditional> ::= "if" <boolean_expression> "then"

<var> ::= [<conditional>] "var" "\"" <var_name> (":" <string_literal> | "=" <conditional_expressions> ) ";"

<conditional_expressions> ::= ({<conditional> <expression>}* "else" <expression> | <expression>)

<message> ::= [<conditional>] "message" "\"" <message_name> "\"" "{" (<inner_body>|<mapped_array_field>|<mapped_array_message>) "}"

<property> ::= [<conditional>] "property" "\"" <property_name> ["("<arguments>")"] "\"" (":" <string_literal> | "=" <conditional_expressions> ) ";"

<arguments> ::= <param_name> <literal_or_expression> {"," <param_name> <literal_or_expression> }

<map> ::= [<conditional>] ( "map." <adapter_name> ["("<arguments>")"] | "map" "(" "object:"<object_name> [","<arguments>] ")" ) {" <inner_body> "}"

<operation_or_setter> ::= [<conditional>] (<adapter_operation>|<field_setter>) ";"

<field_setter> ::= [<conditional>] "$" <field_name> (":" <string_literal> | "=" <conditional_expressions> ) 

<adapter_operation> ::= [<conditional>] "." <field_name> "(" <arguments> ")" [ "{" (<mapped_array_field>|<mapped_array_message>) "}" ]

<mapped_array_field> ::= "$" <field_name> "(" <arguments> ["," "filter" "=" <boolean_expression> ]  ")" "{" <inner_body> "}"

<mapped_array_message> ::= "[" <message_name> "]"  [ "(" "filter" "=" <boolean_expression> ")" ] "{" <inner_body> "}"

<expression> ::= <see navajo expression language>

<boolean_expression> ::= <see navajo expression language>
```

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

# Feedback Marte

I am going to not take into account other feedback given.

### Is this the right time? 
First a major point for me. You want to go to Navajo 3.0 while we still have 1.0 (tsl) instances, and not all constructions used in tsl are possible in navascript (2.0)? I think you are too fast and should ensure we are completely onto 2.0 before designing 3.0. Experience shows that there will not be a massive conversion project to rewrite which means you are asking people to support three different styles alongside each other. Two is possible, three is a no-go for me.

### Request and response 
You are going JSON style. I understand the thought but we have already noticed that there are limitations to this. For both I would meticulously check if you can communicate all current property types (and expect problems), and for the response you are never going to be able to output a selection property. Selection properties are a necessary evil that need to be supported, too many scripts depend on this!

### If/then/else construction
You have an if/then/else construction using : and ,. I didn't find this to be readable, even after understanding the construction. I'd suggest following Java with ? and : instead, or as suggested above the literal keywords if, then and else.

### $ as access to the Adapter
You are using $ for all access to the adapter, both getting a value ($transactionContext) as well as setting it (again $transactionContext). I really like how the current Navascript differentiates between setting and getting and would like that to be a lot clearer than you designed it right now. So you cannot accidentally mix up a setting with a getting. So another character for setting to an adapter?

### The use of :=
Initially I didn't get the difference between := and = when reading the example script. Then the explanation followed and I understood. But I dislike this choice a lot. The difference between an expression and a non-expression (which can be a number too, or a double, or a date, not just a string!) should be in the expression, not in the assignment operator. So just use quotes or something in that vein. As an added complication, using := for this means we will be using all three assignment/comparison operators :=, = and ==. There are languages using the first two (assignment :=, comparison =) and other languages using the latter two (assignment =, comparison ==) and if you use all three, people are guaranteed to make mistakes there.

### Loop construction missing
The current navascript has a big problem in my eyes where your loop construction depends on where your information is coming from. If you come from the indoc you are using map.arraymessage, if you come from a sql query it is sqlquery.resultSet, from a just executed script navajomap.messages, from an already existing message on the outdoc map.joinmessage. I understand why this is like this right now but would like to see a consolidation in techniques (just using the same name in the different maps would help a ton) and view this as a missed opportunity in a Navascript 3.0. 

### Feedback of others
I totally agree with Roelof that the IDE should be taken into account. In the end the current difficulties with developing navascript do not just stem from the language, but also from the xsd not being up to date (it is significantly old) and not being able to be updated easily with new adapter definitions. First priority should be to ensure code completion in one form or another is and will be supported with any change to the server you are running.

# A Try 

```javascript
include external/mongo/user/include/IncludeUserDataParams

var PeriodId = 
	if $exists('PeriodId') AND GetSelectedValue($propertyObject('PeriodId')) != '-1' then GetSelectedValue($propertyObject('PeriodId'))
	if $exists('Period') then GetSelectedValue($propertyObject('Period'))
	else  -1;


map.navajomap(useCurrentOutDoc=true) {

	$createproperty(name='/MatchEvents/MatchId',value=[/CountMatchEvents/MatchId]);
	$performOrderBy = true;

	$callwebservice(name='matchreport/entity/ProcessQueryMatchEvents',append='/');
	$messagePointer(value='/MatchEvents/MatchEvent');

	message "MatchEventCards" (orderby='OffsetTime' ) {


		$messages(filter=$property('TypeOfEvent') == 4 OR $property('TypeOfEvent') == 5) {

			property "PersonId"  = $property('PersonId');

			property "Name"  = $property('Name');

			property "TypeOfEventId"  = $property('TypeOfEvent');

			property "TypeOfEvent"  = 
				if [/__globals__/ApplicationInstance] == 'KNVB' AND $property('RoleId') != 'PLAYER_DEFAULT' then Lookup('SendOffTeamOfficial')
				else  GetSelectedName($propertyObject('TypeOfEvent'));

			property "ChargeCodeId"  = $property('ChargeCodeId');

			property "ChargeCodeDescription" (length:6,type:string,direction:in) = 
				if !IsEmpty($property('ChargeCodeId')) then SingleValueQuery('sportlinkkernel:SELECT code FROM disciplinechargecode WHERE chargecodeid = ?', $property('ChargeCodeId')) 
				else  '';

			property "Team"  = $property('TeamName');

			var PeriodId = 
				if $exists('PeriodId') AND GetSelectedValue($propertyObject('PeriodId')) != '-1' then GetSelectedValue($propertyObject('PeriodId'))
				if $exists('Period') then GetSelectedValue($propertyObject('Period'))
				else  -1;

			var PeriodId = -1;

			property "Period"  = MongoFetchCodeTable('mongoreplicate', 'MATCH_EVENT_PERIOD', '' + [/@PeriodId], [/@UserLanguage]);

			property "PeriodId"  = [/@PeriodId];

			property "MatchId" (length:8,description:Wedstrijdnummer,type:integer,direction:out) = [/CountMatchEvents/MatchId];

			property "EventId" (length:8,description:Gebeurtenisnummer,type:integer,direction:out) = 1;

			property "OffsetTime" (length:8,description:Offset tijd,type:string,direction:in) = $property('OffsetTime');

			property "PersonName" (type:string,direction:out) = $property('Name');

			property "FormattedName" (description:Naam geformatteerd,type:string,direction:out) = $property('Name');

			property "TeamId" (type:string,direction:out) = $property('TeamId');

		}

	}


	message "MatchEventReplacements" (orderby='OffsetTime' ) {


		$messages(filter=$property('TypeOfEvent') == 9 OR $property('TypeOfEvent') == 10) {

			property "PersonId"  = $property('PersonId');

			property "FullName"  = 
				if $property('TypeOfEvent') == '10' then 'uit: ' + IfElse($property('ShirtNumber') != null, $property('ShirtNumber') + ': ', '') + $property('Name') + ' in: ' + IfElse($property('OtherPersonShirtNumber') != null, $property('OtherPersonShirtNumber') + ': ', '') + $property('OtherPersonName')
				else  $property('Name');

			property "Team"  = $property('TeamName');

			var PeriodId = 
				if $exists('PeriodId') AND GetSelectedValue($propertyObject('PeriodId')) != '-1' then GetSelectedValue($propertyObject('PeriodId'))
				if $exists('Period') then GetSelectedValue($propertyObject('Period'))
				else  -1;

			var PeriodId = -1;

			property "Period"  = MongoFetchCodeTable('mongoreplicate', 'MATCH_EVENT_PERIOD', '' + [/@PeriodId], [/@UserLanguage]);

			property "PeriodId"  = [/@PeriodId];

			property "TypeOfEventId"  = $property('TypeOfEvent');

			property "TypeOfEvent"  = $property('TypeOfEvent');

			property "MatchId" (length:8,description:Wedstrijdnummer,type:integer,direction:out) = [/CountMatchEvents/MatchId];

			property "EventId" (length:8,description:Gebeurtenisnummer,type:integer,direction:out) = 1;

			property "OtherPersonId" (length:8,description:Wissel persoonscode,type:integer,direction:out) = $property('OtherPersonId');

			property "OffsetTime" (length:8,description:Offset tijd,type:string,direction:in) = $property('OffsetTime');

			property "PersonName" (type:string,direction:out) = $property('Name');

			property "FormattedName" (description:Naam geformatteerd,type:string,direction:out) = $property('Name');

			property "OtherPersonName" (type:string,direction:out) = $property('OtherPersonName');

			property "FormattedOtherName" (description:Naam geformatteerd,type:string,direction:out) = $property('OtherPersonName');

			property "TeamId" (type:string,direction:out) = $property('TeamId');

		}

	}


	message "MatchEventGoals" (orderby='OffsetTime' ) {


		$messages(filter=($property('PeriodId') != 17 AND $property('Period') != 17) AND ($property('TypeOfEvent') == 6 OR $property('TypeOfEvent') == 7 OR $property('TypeOfEvent') == 0 OR $property('TypeOfEvent') == 401 OR $property('TypeOfEvent') == 402 OR $property('TypeOfEvent') == 403)) {

			property "MatchId" (length:8,description:Wedstrijdnummer,type:integer,direction:out) = [/CountMatchEvents/MatchId];

			property "EventId" (length:8,description:Gebeurtenisnummer,type:integer,direction:out) = 1;

			property "PersonId"  = $property('PersonId');

			property "Name"  = $property('Name');

			property "FormattedName" (description:Naam geformatteerd,type:string,direction:out) = $property('Name');

			property "OffsetTime" (length:8,description:Offset tijd,type:string,direction:in) = $property('OffsetTime');

			var PeriodId = 
				if $exists('PeriodId') AND GetSelectedValue($propertyObject('PeriodId')) != '-1' then GetSelectedValue($propertyObject('PeriodId'))
				if $exists('Period') then GetSelectedValue($propertyObject('Period'))
				else  -1;

			var PeriodId = -1;

			property "PeriodId"  = [/@PeriodId];

			property "Period"  = MongoFetchCodeTable('mongoreplicate', 'MATCH_EVENT_PERIOD', '' + [/@PeriodId], [/@UserLanguage]);

			property "TypeOfEventId"  = $property('TypeOfEvent');

			property "TypeOfEvent"  = GetSelectedName($propertyObject('TypeOfEvent'));

			property "Team"  = $property('TeamName');

			property "TeamId" (type:string,direction:out) = $property('TeamId');

		}

	}

	var HomeScore = 0;

	var AwayScore = 0;

	var OrderBy = 
		if [/__globals__/ApplicationInstance] == 'KNVB' then 'Period,PeriodId,OffsetTime,OffsetExtraTime'
		else  'OffsetTime';


	map.navajomap(useCurrentMessages='MatchEvents') {

		$performOrderBy = true;

		$createproperty(name='/Input/OrderBy',value=[/@OrderBy]);
		$callwebservice(name='matchreport/ProcessSortMatchEventsForScores');
		$messagePointer(value='/MatchEvents');

		message "Scores"  {


			$messages(filter=($property('PeriodId') != 17 AND $property('Period') != 17) AND ($property('TypeOfEvent') == 0 OR $property('TypeOfEvent') == 6 OR $property('TypeOfEvent') == 7 OR $property('TypeOfEvent') == 401 OR $property('TypeOfEvent') == 402 OR $property('TypeOfEvent') == 403)) {

				property "PersonId" (type:string,direction:out) = $property('PersonId');

				property "FullName" (type:string,direction:out) = $property('Name');

				property "Team" (type:string,direction:out) = 
					if $property('TeamId') == [/CountMatchEvents/HomeTeamId] then 'HOMETEAM'
					else  'AWAYTEAM';

				var PeriodId = $property('PeriodId');

				var PeriodName = MongoFetchCodeTable('mongoreplicate', 'MATCH_EVENT_PERIOD', '' + [/@PeriodId], [/@UserLanguage]);

				property "When" (type:string,direction:out) = 
					if $property('TypeOfEvent') == 7 then [/@PeriodName] + ' (' + $property('OffsetTime') + '\\\') [ED]'
					if $property('TypeOfEvent') == 0 then [/@PeriodName] + ' (' + $property('OffsetTime') + '\\\') [PEN]'
					else  [/@PeriodName] +  ' (' + $property('OffsetTime') + '\\\')';

				var HomeScore = 
					if $property('TeamId') == [/CountMatchEvents/HomeTeamId] AND $property('TypeOfEvent') == 403 then [/@HomeScore] + 3
					if $property('TeamId') == [/CountMatchEvents/HomeTeamId] AND $property('TypeOfEvent') == 402 then [/@HomeScore] + 2
					if $property('TeamId') == [/CountMatchEvents/HomeTeamId] AND $property('TypeOfEvent') != 7 then [/@HomeScore] + 1
					if $property('TeamId') == [/CountMatchEvents/AwayTeamId] AND $property('TypeOfEvent') == 7 then [/@HomeScore] + 1
					else  [/@HomeScore];

				var AwayScore = 
					if $property('TeamId') == [/CountMatchEvents/AwayTeamId] AND $property('TypeOfEvent') == 403 then [/@AwayScore] + 3
					if $property('TeamId') == [/CountMatchEvents/AwayTeamId] AND $property('TypeOfEvent') == 402 then [/@AwayScore] + 2
					if $property('TeamId') == [/CountMatchEvents/AwayTeamId] AND $property('TypeOfEvent') != 7 then [/@AwayScore] + 1
					if $property('TeamId') == [/CountMatchEvents/HomeTeamId] AND $property('TypeOfEvent') == 7 then [/@AwayScore] + 1
					else  [/@AwayScore];

				property "Score" (type:string,direction:out) = [/@HomeScore] + ' - ' + [/@AwayScore];

				property "OffsetTime" (length:8,description:Offset tijd,type:string,direction:in) = $property('OffsetTime');

				property "PeriodId" (type:integer,direction:out) = [/@PeriodId];

				property "Period" (type:string,direction:out) = [/@PeriodName];

				property "TypeOfEvent" (type:integer,direction:out) = ToInteger( $property('TypeOfEvent') );

			}

		}

		var HomeRedCardCount = 0;

		var AwayRedCardCount = 0;

		var HomeYellowCardCount = 0;

		var AwayYellowCardCount = 0;

		var HomeSubstitutionCount = 0;

		var AwaySubstitutionCount = 0;

		var HomeTimePenaltyCount = 0;

		var AwayTimePenaltyCount = 0;

		var HomeScore = 0;

		var AwayScore = 0;

		var HomeScoreHalfTime = 0;

		var AwayScoreHalfTime = 0;

		var HomeScoreSecondHalf = 0;

		var AwayScoreSecondHalf = 0;

		var HomeScoreFirstExt = 0;

		var AwayScoreFirstExt = 0;

		var HomeScoreSecondExt = 0;

		var AwayScoreSecondExt = 0;

		var HomeScorePenaltySeries = 0;

		var AwayScorePenaltySeries = 0;

		var HasPenaltySeries = false;

		var HasSecondExtention = false;

		var HasFirstExtention = false;

		var ChargeCodeFormsRequired = false;


		message "Count" (mode:ignore_) {


			$messages(filter=null) {

				var HomeRedCardCount = [/@HomeRedCardCount] + 1;

				var AwayRedCardCount = [/@AwayRedCardCount] + 1;

				var HomeYellowCardCount = [/@HomeYellowCardCount] + 1;

				var AwayYellowCardCount = [/@AwayYellowCardCount] + 1;

				var HomeSubstitutionCount = [/@HomeSubstitutionCount] + 1;

				var AwaySubstitutionCount = [/@AwaySubstitutionCount] + 1;

				var HomeTimePenaltyCount = [/@HomeTimePenaltyCount] + 1;

				var AwayTimePenaltyCount = [/@AwayTimePenaltyCount] + 1;

				var HomeScore = 
					if $property('TeamId') == [/CountMatchEvents/HomeTeamId] AND $property('TypeOfEvent') == 403 then [/@HomeScore] + 3
					if $property('TeamId') == [/CountMatchEvents/HomeTeamId] AND $property('TypeOfEvent') == 402 then [/@HomeScore] + 2
					if $property('TeamId') == [/CountMatchEvents/HomeTeamId] AND $property('TypeOfEvent') != 7 then [/@HomeScore] + 1
					if $property('TeamId') == [/CountMatchEvents/AwayTeamId] AND $property('TypeOfEvent') == 7 then [/@HomeScore] + 1
					else  [/@HomeScore];

				var AwayScore = 
					if $property('TeamId') == [/CountMatchEvents/AwayTeamId] AND $property('TypeOfEvent') == 403 then [/@AwayScore] + 3
					if $property('TeamId') == [/CountMatchEvents/AwayTeamId] AND $property('TypeOfEvent') == 402 then [/@AwayScore] + 2
					if $property('TeamId') == [/CountMatchEvents/AwayTeamId] AND $property('TypeOfEvent') != 7 then [/@AwayScore] + 1
					if $property('TeamId') == [/CountMatchEvents/HomeTeamId] AND $property('TypeOfEvent') == 7 then [/@AwayScore] + 1
					else  [/@AwayScore];

				var HomeScoreHalfTime = 
					if $property('TeamId') == [/CountMatchEvents/HomeTeamId] AND $property('TypeOfEvent') != 7 then [/@HomeScoreHalfTime] + 1
					if $property('TeamId') == [/CountMatchEvents/AwayTeamId] AND $property('TypeOfEvent') == 7 then [/@HomeScoreHalfTime] + 1
					else  [/@HomeScoreHalfTime];

				var AwayScoreHalfTime = 
					if $property('TeamId') == [/CountMatchEvents/AwayTeamId] AND $property('TypeOfEvent') != 7 then [/@AwayScoreHalfTime] + 1
					if $property('TeamId') == [/CountMatchEvents/HomeTeamId] AND $property('TypeOfEvent') == 7 then [/@AwayScoreHalfTime] + 1
					else  [/@AwayScoreHalfTime];

				var HomeScoreSecondHalf = 
					if $property('TeamId') == [/CountMatchEvents/HomeTeamId] AND $property('TypeOfEvent') != 7 then [/@HomeScoreSecondHalf] + 1
					if $property('TeamId') == [/CountMatchEvents/AwayTeamId] AND $property('TypeOfEvent') == 7 then [/@HomeScoreSecondHalf] + 1
					else  [/@HomeScoreSecondHalf];

				var AwayScoreSecondHalf = 
					if $property('TeamId') == [/CountMatchEvents/AwayTeamId] AND $property('TypeOfEvent') != 7 then [/@AwayScoreSecondHalf] + 1
					if $property('TeamId') == [/CountMatchEvents/HomeTeamId] AND $property('TypeOfEvent') == 7 then [/@AwayScoreSecondHalf] + 1
					else  [/@AwayScoreSecondHalf];

				var HomeScoreFirstExt = 
					if $property('TeamId') == [/CountMatchEvents/HomeTeamId] AND $property('TypeOfEvent') != 7 then [/@HomeScoreFirstExt] + 1
					if $property('TeamId') == [/CountMatchEvents/AwayTeamId] AND $property('TypeOfEvent') == 7 then [/@HomeScoreFirstExt] + 1
					else  [/@HomeScoreFirstExt];

				var AwayScoreFirstExt = 
					if $property('TeamId') == [/CountMatchEvents/AwayTeamId] AND $property('TypeOfEvent') != 7 then [/@AwayScoreFirstExt] + 1
					if $property('TeamId') == [/CountMatchEvents/HomeTeamId] AND $property('TypeOfEvent') == 7 then [/@AwayScoreFirstExt] + 1
					else  [/@AwayScoreFirstExt];

				var HomeScoreSecondExt = 
					if $property('TeamId') == [/CountMatchEvents/HomeTeamId] AND $property('TypeOfEvent') != 7 then [/@HomeScoreSecondExt] + 1
					if $property('TeamId') == [/CountMatchEvents/AwayTeamId] AND $property('TypeOfEvent') == 7 then [/@HomeScoreSecondExt] + 1
					else  [/@HomeScoreSecondExt];

				var AwayScoreSecondExt = 
					if $property('TeamId') == [/CountMatchEvents/AwayTeamId] AND $property('TypeOfEvent') != 7 then [/@AwayScoreSecondExt] + 1
					if $property('TeamId') == [/CountMatchEvents/HomeTeamId] AND $property('TypeOfEvent') == 7 then [/@AwayScoreSecondExt] + 1
					else  [/@AwayScoreSecondExt];

				var HomeScorePenaltySeries = 
					if $property('TeamId') == [/CountMatchEvents/HomeTeamId] then [/@HomeScorePenaltySeries] + 1
					else  [/@HomeScorePenaltySeries];

				var AwayScorePenaltySeries = 
					if $property('TeamId') == [/CountMatchEvents/AwayTeamId] then [/@AwayScorePenaltySeries] + 1
					else  [/@AwayScorePenaltySeries];

				var HasPenaltySeries = true;

				var HasSecondExtention = true;

				var HasFirstExtention = true;

				var ChargeCodeId = $property('ChargeCodeId');

				include include/chargecodeform/MapChargeCodeIdToFormId

				var ChargeCodeFormsRequired = [/@ChargeCodeFormsRequired] OR [/@FormId] != null;

			}

		}


		message "CountMatchEvents"  {

			property "HomeRedCardCount"  = [/@HomeRedCardCount];

			property "AwayRedCardCount"  = [/@AwayRedCardCount];

			property "HomeYellowCardCount"  = [/@HomeYellowCardCount];

			property "AwayYellowCardCount"  = [/@AwayYellowCardCount];

			property "HomeSubstitutionCount"  = [/@HomeSubstitutionCount];

			property "AwaySubstitutionCount"  = [/@AwaySubstitutionCount];

			property "HomeTimePenaltyCount" (direction:out) = [/@HomeTimePenaltyCount];

			property "AwayTimePenaltyCount" (direction:out) = [/@AwayTimePenaltyCount];

			property "HomeScore" (description:Thuis,type:integer,direction:out) = [/@HomeScore];

			property "AwayScore" (description:Uit,type:integer,direction:out) = [/@AwayScore];

			property "HomeScoreHalfTime" (description:Thuis,type:integer,direction:out) = [/@HomeScoreHalfTime];

			property "AwayScoreHalfTime" (description:Uit,type:integer,direction:out) = [/@AwayScoreHalfTime];

			property "HomeScoreSecondHalf" (description:Thuis,type:integer,direction:out) = [/@HomeScoreSecondHalf];

			property "AwayScoreSecondHalf" (description:Uit,type:integer,direction:out) = [/@AwayScoreSecondHalf];

			property "HomeScoreFirstExt" (description:Thuis,type:integer,direction:out) = [/@HomeScoreFirstExt];

			property "AwayScoreFirstExt" (description:Uit,type:integer,direction:out) = [/@AwayScoreFirstExt];

			property "HomeScoreSecondExt" (description:Thuis,type:integer,direction:out) = [/@HomeScoreSecondExt];

			property "AwayScoreSecondExt" (description:Uit,type:integer,direction:out) = [/@AwayScoreSecondExt];

			property "HomeScorePenaltySeries" (description:Thuis,type:integer,direction:out) = [/@HomeScorePenaltySeries];

			property "AwayScorePenaltySeries" (description:Uit,type:integer,direction:out) = [/@AwayScorePenaltySeries];

			property "HasPenaltySeries"  = [/@HasPenaltySeries];

			property "HasFirstExtention"  = [/@HasFirstExtention];

			property "HasSecondExtention"  = [/@HasSecondExtention];

			property "ChargeCodeFormsRequired"  = [/@ChargeCodeFormsRequired];

		}


		antimessage "'MatchEvents'" ;
	}

}
```