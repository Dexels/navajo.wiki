# Table of contents:
* [Declarations](#declarations)
* [Conditions](#conditions)
* [Validations](#validations)

# Declarations
### Param

Defining a parameter: 
  ``` xml
    <!-- Parameters can have an if-else construct like the one in the following example -->
    <param name="ParamName">
        <!-- condition if [/@IsTrue] is true then its sets the Variable true -->
        <expression condition="[/@IsTrue]" value="true"/>
        <!-- Else it will set it to false -->
        <expression value="false"/>
    </param>
  ```
A parameter can have more then one conditioned expression. If a condition is true the parameter is assigned a value and the rest of the expressions are not evaluated.

 Referencing:
 ``` xml
    [/@ParamName]
 ```
 Re-assigning value:
 ``` xml
    <param name="RowId">
        <expression value="0" />
    </param>
    ...
    <param name="RowId">
        <expression value="[/@RowId] + 1" />
    </param>
 ```

### Message
A message has a name, Possible other attributes: type, condition, filter, 
You can define an empty message and use its reference in the _appendTo_ attribute of the tag _navajomap.callwebservice_ .

``` xml
    <message name="MessageName" type="array" />
```
You can remove a message so it won't be returned in the response:
``` xml    
    <!-- Remove this message to make sure we have to create a new one -->
    <antimessage name="MessageTmp"/>
```

### Property
Properties are declared inside a message. To refer to a property of another message use: $property('propertyname') or $../property('propertyname') depending where the property is nested.

``` xml
    <property name="date" direction="out">
        <expression value="$property('Date')" />
    </property>

    <property name="time" type="datetime" condition="!IsEmpty( $property('DateTime') )>
        <expression value="ParseDate( FormatDate( $property('DateTime'), 'yyyy/MM/dd HH:mm', 'nl' ), 'yyyy/MM/dd HH:mm' )" />
    </property>
```

[Go to Table of contents](#table-of-contents)

# Conditions

Conditions can be used in all statements e.g. validations, parameters, properties, sqlMap and more.
Conditions can contain:
* ==, != , >=, <= , ! , > , < : these can be used in almost all situations where a condition is being made. Exception is the Query where you should use the ascii signs e.g. \&gt; for >
* AND, OR are used to add multiple conditions
* SingleValueQuery: e.g. SingleValueQuery('_transactionContext_: _query_', _parameters_ ) == '1'
* functions: IsEmpty, Size

 Examples:
 ``` xml
    <!-- the condition is the value of this boolean parameter -->
    <param name="Param1">
        <expression value="Size([/@SomeArray]) != 0"/>
    </param>
  ```
  ``` xml
    <param name="Param2">
        <expression condition="![/@IsTrue]" value="[/@Param1]"/>
        <expression value="null"/>
    </param>
  ```
  ``` xml
    <param name="Param3">
        <!-- if exists and not empty use the input param, otherwise use value out query -->
        <expression condition="?[/Input/AnInputParam] AND !IsEmpty( [/Input/AnInputParam] )" value="[/Input/AnInputParam]"/>
        <expression value="$columnValue('QueryColumName')"/>
    </param>
```

[Go to Table of contents](#table-of-contents)

# Validations
It is possible to break the code on a condition.
``` xml
   <break condition="IsEmpty( $userId )" /> <!-- Break if no data is found -->
```
You can also show an error message:
``` xml
   <break condition="IsEmpty( [/@ClubId] )" error="'Missing ClubId'" />
```

``` xml
   <break condition="IsEmpty( $propertyOrElse('/SearchCriteria/FromDate', null) )"
               conditionId="'INVALID_MISSING_INPUT'"
               conditionDescription="GetValidationDescription('INVALID_MISSING_INPUT')" />
```
Another way to validate is to use the `<validation>` tag
Validations are being processed before any other part of the navascript. Before param declarations or includes that are above it and even **before the debug** statements. Therefor, it is recommended to put it first thing in the navascript. 

``` xml
<validations>
    <!-- necessary : code -> code of the error message that should be triggered -->
    <check code="23">
        <!-- What should be checked for? If true check is being triggered -->
	SingleValueQuery('_transactionContext_: _query_', _parameters_ ) == '1'
    </check>
    <!-- one validation contains multiple checks, and each check can contain a condition -->
    <check condition="application != knvb" code="24">
	SingleValueQuery('_transactionContext_: _query_', _parameters_ ) != '0'
    </check>
</validations>
```

Sometimes the codes already hint what is being checked
``` xml 
<validations>
        <check code="REQUIRED_OFFICIAL_PERSONID">
            !IsEmpty( [/MatchOfficialAction/PublicPersonId] )
        </check>
        <check code="REQUIRED_OFFICIAL_POSITION" condition="!( [/MatchOfficialAction/OfficialType] == 'FIRSTOFFICIAL' OR [/MatchOfficialAction/OfficialType] == 'SECONDOFFICIAL' )">
            !IsEmpty( [/MatchOfficialAction/OfficialPosition] )
        </check>
        <check code="REQUIRED_OFFICIAL_SUBTYPE" condition="!( [/MatchOfficialAction/OfficialType] == 'FIRSTOFFICIAL' OR [/MatchOfficialAction/OfficialType] == 'SECONDOFFICIAL' )">
            !IsEmpty( [/MatchOfficialAction/OfficialSubtype] )
        </check>
        <check code="REQUIRED_OFFICIAL_TYPE">
            !IsEmpty( [/MatchOfficialAction/OfficialType] )
        </check>
    </validations>
```

[Go to Table of contents](#table-of-contents)

[Go to Table of contents](#table-of-contents)

[Go to Table of contents](#table-of-contents)

[Go to Table of contents](#table-of-contents)

[Go to Table of contents](#table-of-contents)