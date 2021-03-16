# Table of contents:
* [Declarations](#declarations)
* [Definitions](#definitions)
* [Includes](#includes)
* [Conditions](#conditions)
* [Validations](#validations)
* [Queries](#queries)
* [Calling a webservice](#calling-a-webservice)
* [Looping](#looping)
* [Join message](#join-message)
* [Copy message](#copy-message)
* [Arrays](#arrays)
* [Helpful functions](#helpful-functions)
* [Debugging](#debugging)
* [Helpful files](#helpful-files)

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
...
<!-- Reset RowId when reaching 100, this can also be done with a condtion on the expression -->
<param name="RowId" condition="[/@RowId] &gt;= 100">
    <expression value="0" />
</param>
```

### Message
A message has a name, Possible other attributes: type, condition, filter.  
You can define an empty message and use its reference in the _appendTo_ attribute of the tag _navajomap.callwebservice_ .

``` xml
<message name="MessageName" type="array" />
```
You can remove a message so it won't be returned in the response:
``` xml    
<!-- Remove this message to make sure we have to create a new one -->
<antimessage name="MessageTmp"/>
```

There are two types of messages: the ones that are incoming (saved to the in-doc) and the outgoing (saved to the out-doc) ones.

Learn more about [Calling a webservice](#calling-a-webservice) and [Looping](#looping)

#### __important to know__:  
Two or more messages with the same name are merged together by Navajo.


### Property
Properties are declared inside a message. You can refer to a property with $property('PropertyName'). This property is declared in the same map. or $../property('PropertyName') If the property is in a parent map.

``` xml
<property name="date" direction="out">
    <expression value="$property('Date')" />
</property>

<!-- property will not be defined if the condtion is false -->
<property name="time" type="datetime" condition="!IsEmpty( $property('DateTime') )">
    <expression value="ParseDate( FormatDate( $property('DateTime'), 'yyyy/MM/dd HH:mm', 'nl' ), 'yyyy/MM/dd HH:mm' )" />
</property>
```
propertyOrElse is only available in maps that support it.

Properties in het indoc verkrijg je via [/InDoc/PropertyName]

Another way to have a default value if a property doesn't exist is with __propertyOrElse__

``` xml
<param name="IsSuccess">
    <expression value="$propertyOrElse('/Result/UpdateCount', 0) != 0" />
</param>
```

You can get property type with `GetPropertyType('PropertyName')`. This can be useful in a condition.

[Go to Table of contents](#table-of-contents)

# Definitions

In an message array we can define a definiton to the array element message with **type="definition"**. In a definition you don't give the properties a value. you only define what kind of value it will be.
``` xml
<message name="ClubMembership" type="definition">
    <property name="ClubId" type="string" reference="navajo://definition/Club/ClubId"/>
    <property name="RelationStart" type="date" description="Begindatum"/>
    <property name="RelationEnd" type="date" description="Einddatum"/>
</message>           
```

Entity can extands another entity and add more proprties.
``` xml
<message name="ClubPerson" extends="navajo://definition/Person">
    <property name="UnionId" type="string" key="true,id=club1" description="Bond id"/>
    <property name="ClubId" type="string" key="true,id=club1" description="Relatiecode vereniging"/>
    <property name="RelationType" type="string" method="response" description="Lidsoortcode"/>
</message>
```        
You can make a property NOT nullable:

``` xml
<property name="TeamCode" type="string" subtype="nullable=false"/>
```

You can define an ENUM:

``` xml
 <property name="TypeOfTeam" type="string" subtype="nullable=false,enum=UNION;CLUB" description="This contaions either UNION or CLUB" />    
```

[Go to Table of contents](#table-of-contents)

# Includes

It is good practice to put a piece of script that is being repeated in another script and include it where you would repeat it. 

When you include a script it is like it is being copied to the place you include it. In the included script you can access parameters from outside but make sure you don't assume they are declared.

```xml 
<include script="clubweb/include/ClubConnect" />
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
<!-- the condition is the value of this boolean parameter 
It is better to use &gt; and &lt; instead of > and < to avoid parsing errors. It is after all an XML-->
<param name="Param1">
    <expression value="Size([/@SomeArray]) &gt; 0"/>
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
    <!-- if exists ,not null and not empty use the input param, otherwise use value out query -->
    <expression condition="?[/Input/AnInputParam] AND !IsEmpty( [/Input/AnInputParam] )" value="[/Input/AnInputParam]"/>
    <expression value="$columnValue('QueryColumName')"/>
</param>

<param name="Param4">
    <expression condition="ExistProperty( [/Input/AnInputParam] )" value="[/Input/AnInputParam]"/>
    <expression value="null"/>
</param>
```

The difference between ```?[/PropertyName]``` and ```ExistProperty( [/PropertyName] )``` is the first one checks if a proprty exists AND is not NULL and the second checks if a property exists, the property can have the value NULL.

[Go to Table of contents](#table-of-contents)

# Validations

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

A good practice is to let codes already hint what is being checked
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

As an alternative to validation - it is possible to break the code on a condition.
There are 3 attributes and a break behaved differently depending on the attributes you give.

A break without a conditionId or error tag is simply noted in the logs and don't get noticed higher in the tree of calling web services
``` xml
<break condition="IsEmpty( $userId )" /> 
```

A break with error is a real crash that will also appear in the logs as such and you will also notice in the tree of calling webservices. 
``` xml
<break condition="IsEmpty( [/@ClubId] )" error="'Missing ClubId'" />
```

The break with conditionId behaves the same as a failing validation and typically the front end will handle and show a neat error message on the user's screen.
``` xml
<break condition="IsEmpty( $propertyOrElse('/SearchCriteria/FromDate', null) )"  
       conditionId="'INVALID_MISSING_INPUT'" 
       conditionDescription="GetValidationDescription('INVALID_MISSING_INPUT')" />
```
You can ignore this at any time if you use breakOnConditionError = false when calling a web service. for example
``` xml
<navajomap.callwebservice name="'WebserviceName'" breakOnConditionError="true" />
```
But usually you want to break the code and avoid a scenario that shouldn't occur. __conditionId__ is then an "expected" error that you want to catch before it causes problems further down the line.

[Go to Table of contents](#table-of-contents)

# Queries
For Queries on the database we use the tag <map.sqlquery>
Different connections to databases can be chosen. To find the one you need its best to check the _resources.xml_ file.

``` xml
<map.sqlquery>
  <!-- It is possible to reuse the TransactionContext if there is an existing one available -->
  <sqlquery.datasource condition="!?[/TransactionContext/TransactionContext]" value="'sportlinkkernel'"/>
  <sqlquery.transactionContext condition="?[/TransactionContext/TransactionContext]" value="[/TransactionContext/TransactionContext]"/>
  <param name="TransactionContext">
      <expression value="$transactionContext"/>
  </param>

  <!-- You can declare the Query in a param before -->
  <sqlquery.query value="[/@Query]"/>

  <!-- or you can write the sql query directly here -->
  <sqlquery.query xml:space="preserve">
    SELECT element
    ,      element2 AS testing
    FROM   table
  </sqlquery.query>

  <!-- create a message from the sql map -->
  <message name="MessageName">
    <!-- sqlquery.resultSet loops over the resultSet of the query -->
    <sqlquery.resultSet>
       <property name="PropertyName">
          <expression value="$columnValue( 'element' )" />
       </property>
       <property name="PropertyName2">
          <expression value="$columnValue( 'testing' )" />
       </property>
    </sqlquery.resultSet>
  </message>
</map.sqlquery>
```

Sometimes you need to have parameters value in the query. You write the sql query with a '?' as a placeholder.

``` xml 
<sqlquery.query>
   SELECT CAST( amount AS NUMBER(20,2) ) AS amount  
   FROM   fin_disciplineproduct
   WHERE  dossierid = ?
</sqlquery.query>
<!-- replacing placeholder with value -->
<sqlquery.addParameter value="[/@DossierId]" />
```
If your parameter is an array of values and it's length is dynamic, you can use the function _ParameterList_ to create the amount of placeholders needed. 
One option is to to put the sql query in quotes. 

``` xml 
<sqlquery.query>
   <value>
      '
      SELECT  vm.matchid
      ,       vm.status
      ,       vm.classname
      ,       vm.hometeam                      AS hometeamid
      ,       vm.awayteam                      AS awayteamid
      ,       vm.hometeamname
      ,       vm.awayteamname
      FROM    vw_matches vm,
      WHERE   vm.calendardate IS NOT NULL
      AND     vm.matchid IN (' + ParameterList( Size( [/@ActivityIds] ) ) + ')'
   </value>
</sqlquery.query>
<!-- replace multiple parameters -->
<field name="multipleParameters">
    <expression value="FormatStringList( [/@ActivityIds], ';' )"/>
</field>
```

Another options is to split the query:
```xml
<param name="Query">
    <expression xml:space="preserve">
        SELECT  vm.matchid
        ,       vm.status
        ,       vm.classname
        ,       vm.hometeam                      AS hometeamid
        ,       vm.awayteam                      AS awayteamid
        ,       vm.hometeamname
        ,       vm.awayteamname
        FROM    vw_matches vm,
        WHERE   vm.calendardate IS NOT NULL
        AND     vm.matchid IN (' + ParameterList( Size( [/@ActivityIds] ) ) + ')'
   </expression>
</param>
<sqlquery.query value="[/@Query] + ParameterList( Size( [/@ActivityIds] ) ) + ')'"/>        
<!-- replace multiple parameters the same way as in the previous example-->
...
```
And a third way is to use one placeholder ( # ) and then replace it with the output of the function that generates multiple ? placeholders
```xml
<param name="Query">
    <expression xml:space="preserve">
        SELECT  vm.matchid
        ,       vm.status
        ,       vm.classname
        ,       vm.hometeam                      AS hometeamid
        ,       vm.awayteam                      AS awayteamid
        ,       vm.hometeamname
        ,       vm.awayteamname
        FROM    vw_matches vm,
        WHERE   vm.matchid IN ( # )
        AND     vm.calendardate IS NOT NULL  
   </expression>
</param>
<param name="Query">
    <expression value="StringFunction('replaceAll', [/@Query], '#', ParameterList( Size( [/@ActivityIds] ) ) )"/>
</param>

<sqlquery.query value="[/@Query]">
<!-- replace multiple parameters the same way as in the previous example-->
...
```
__<sqlquery.query>__ is for SELECT queries used in GET webservices and __<sqlquery.update>__ is for INSERT, DELETE and UPDATE in POST, PUT en DELETE webservices.

It is possible and common used to split a query to params. That way you can construct a query with conditional parts.
```xml
<map.sqlquery>
    <param name="BaseSelectPart">
        <expression xml:space="preserve">
            SELECT  vm.matchid
            ,       vm.status
            ,       vm.classname
      
```

[Go to Table of contents](#table-of-contents)

# Calling a webservice
When calling another webservice it is possible to write the response message to the outdoc of the current webservice. This is done by using *append* with or without *appendTo*.

__Append__ contains the message name of the called webservice outgoing message that should be appended to another message.

__AppendTo__  contains the message name of the calling webservice outgoing message.

```xml
<map.navajomap condition="Size( [/@ActivityIds] ) != 0">
    <!-- parameters the webservice expects -->
    <navajomap.createproperty name="'/Input/ClubId'" value="[/@ClubId]"/>
    <navajomap.createproperty name="'/Input/ActivityIds'" value="[/@ActivityIds]"/>
    <!-- calling the webservice, the name is the path -->
    <navajomap.callwebservice name="'clubweb/competition/discipline/impl/ProcessGetDisciplineMatchImpl'" append="'/DisciplineMatches'" appendTo="'/DisciplineMatchesTmp'"/>
</map.navajomap>
```

A __messagePointer__ can be used to get the references to the message and its elements. To retrieve the properties stored in the messagePointer *$property( 'PropertyName' )* is necessary.

If you don't use messagePointer it is still possible to access the propetries, you will have to always use the whole path to the property though *$property( '/Result/DossierId' )*.

```xml
<map.navajomap>
    <navajomap.createproperty name="'/Club/ClubIdentifier'" value="[/@ClubId]"/>
    <navajomap.createproperty name="'/SearchCriteria/OrganizationId'" value="[/@ClubId]"/>
    <navajomap.createproperty name="'/SearchCriteria/FromDate'" value="[/@DateFrom]"/>
    <navajomap.createproperty name="'/SearchCriteria/ToDate'" value="[/@DateTo]"/>  
    <navajomap.callwebservice name="'discipline/ProcessQueryClubExclusions'"/>
    <navajomap.messagePointer value="'/ClubCases'" />

    <!-- do things with the message -->
</map.navajomap>
```

__useCurrentMessage__ pass a message or messages along with all their properties to the web service we're calling. we can add and __override__ properties with `navajomap.createproperty` 

```xml
<map.navajomap useCurrentMessages="'Club,Input'">
    <navajomap.createproperty name="'/Input/PublicMatchId'" value="[/Match/PublicMatchId]" />
    <navajomap.callwebservice name="'clubweb/competition/match/impl/ProcessGetMatchImpl'" />
    <navajomap.messagePointer value="'/MatchData'" />  
    <!-- do things with the message -->     
</map.navajomap>
```

[Go to Table of contents](#table-of-contents)

# Looping

### Looping over a query result set

```xml
<message type="array" name="Matches">
    <sqlquery.resultSet>
        <property name="IsMatchExists" type="boolean">
            <expression value="true" />
        </property>
        <property name="MatchStatus">
            <expression value="$columnValue('status')"/>
        </property>        
        <!-- you can create here messages  -->
        <message name="Score">
            <property name="HomeScore" type="integer">
                <expression value="$columnValue('homescore')"/>
            </property>
            <property name="AwayScore" type="integer">
                <expression value="$columnValue('awayscore')"/>
            </property>
        </message>
        <!-- you can even call here another webservice -->
        <message name="HomeTeam">
            <map.navajomap>
                <navajomap.createproperty name="'/Input/TeamId'" value="$../columnValue( 'hometeamid' )"/>
                <navajomap.callwebservice name="'impl/ProcessConstructTeamMessage'" append="'/Team'" appendTo="'.'"/>
            </map.navajomap>
        </message>
    </sqlquery.resultSet>  
</message>      
```

### Looping over an array message in the result 
start with the messagePointer and then navajomap.messages
```xml
<navajomap.messagePointer value="'/ClubCases'" />
<message name="CasesTmp" type="array">
    <navajomap.messages>
        <!-- properties -->
        ...
    </navajomap.messages>    
</message>  
```

### Looping over a property of type selection 
In order to return an array instead of selection with options

``` xml
<!-- PropertyName is a relative path, relative to the previous pointer -->
<navajomap.selectionPointer="'PropertyName'">
    <map ref="selections">
        <!-- Your work can be done here -->
    </map>
</navajomap.selectionPointer>
```

[Go to Table of contents](#table-of-contents)

# Join message

You can combine entries from two messages, based on a related property between them

__joinCondition__ specifies how to join the messages. Could contain more then one condition divided by coma.

__ignoreSource__ when true will not add Message1 and Message2 to the out-doc. 

__suppressProperties__ specify a list of property names, divided by semicolon, to pull from the messages and ignore the rest.

``` xml
<map.joinmessage>
    <joinmessage.join message1="'/Matches'" message2="'/Teams'" type="'outer'" ignoreSource="true" joinCondition="'MatchId=MatchId,TeamId=TeamId'" suppressProperties="'ChecksPassed;ErrorCodeList;ErrorDescriptionList'" ignoreSource="false"/>
    <!-- looping on the combined result set -->
    <message name="Matches">
        <map ref="resultMessage"/>
            <!-- here you can (conditionally) add, remove or changed properties -->
    </message>
</map.joinmessage>
```

[Go to Table of contents](#table-of-contents)


# Copy message

To rename the message appended from the called WS because the entity expect a message with a different name use map.copymessage: 

```xml
<message name="MessageName" type="simple">
    <map.navajomap>
        <navajomap.callwebservice name="'ProcessSomething'" append="'/SomethingMessage/Document'"/>
        <map.copymessage copyMessageFrom="'MessageName/Document'" copyMessageTo="'EmailDocument'" useOutputDoc="true"/>
    </map.navajomap>
</message>
```

[Go to Table of contents](#table-of-contents)

# Arrays

Creat an ampty array:

```xml
<param name="Days">
    <expression value="ToList()" />
</param>
```

Adding 1 element to the existing array:

```xml
<param name="Days">
    <expression value="ToList( [/@Days], 'MON' )" />
</param> 
```

Creating a populated array with more than 2 elements at once:

```xml
<param name="Days">
    <expression  value="ToListAll('MON','TUE','WED','THU','FRI','SAT','SUN')" />
</param> 
```

```Size([/@SomeArray])``` get the length of an array

```[SomeArray@0/PropertyOfElement]``` refering to a specific element in the array using its place in the array

example:

```xml
<property name="DressingRoomHome">
    <expression value="[DressingRooms@0/NormalizedName]" />
</property>
```

### ParameterList 
Create a string with parameter placeholders '?'. expect to get a size. 

```
ParameterList( Size( [/@Days] )
```
To use when constructing a query, for example:

```xml
<param name="QueryPart">
    <expression value="'\n AND columnname  IN (' + ParameterList( Size( [/@Day] ) ) + ')'" />
</param>
```

Replace the parameter placeholders with values out of an Array 

```xml
<field name="multipleParameters">
    <expression value="FormatStringList( [/@Days], ';' )" />
</field>
```

[Go to Table of contents](#table-of-contents)

# Helpful functions

### SingleValueQuery 
can only return one value from the Query as the name suggests. Because of this it can be assigned as a value for an expression and in [validation](#validations) checks.

``` xml
SingleValueQuery('sportlinkkernel: SELECT element FORM table WHERE param = ? ', [/@Parameter])

<!-- Other way to write the Query -->
SingleValueQuery([/@TransactionContext], 'SELECT element FORM table WHERE param = ? ', [/@Parameter])

<!-- It is also possible to make all the arguments into parameters -->
SingleValueQuery([/@TransactionContext], [/@ParamQuery], [/@Parameter], [/@Parameter2])
```

``` xml
<param name="FacilityId">
    <expression value="SingleValueQuery( 'sportlinkkernel: SELECT facilityid FROM vw_matches WHERE matchid = ?', [/@InternalMatchId] )" />
</param>
```

### Lookup

```
Lookup('AlertPersonNotFound', [/@UserLanguage]) )
```

[Go to Table of contents](#table-of-contents)

# Debugging 

The tag `<navascript>` has an available attributes _debug_. You can give it the value true, It will console the request and the response. You can also specify that you only want the response with `debug="response"`. 

The tag `<map.sqlquery>` can also take the attribute _debug_ 

Also, you can write some debug statements to the console anywhere in your code

``` xml
<debug value="'This is the available test ' + [/@ParamName]" />
```

[Go to Table of contents](#table-of-contents)

# Helpful files

* Functions in the bundles in ...
  * the `navajo` repository ...
    * [adapters](/Dexels/navajo/blob/master/server/com.dexels.navajo.adapters/src/com/dexels/navajo/adapter/functions/adapterfunctions.xml) 
    * [function](/Dexels/navajo/blob/master/core/com.dexels.navajo.function/src/com/dexels/navajo/functions/functions.xml) 
    * [function.pdf](/Dexels/navajo/blob/master/optional/com.dexels.navajo.function.pdf/src/com/dexels/navajo/pdf/functions/functions.xml)
    * [resource.http](/Dexels/navajo/blob/master/server/com.dexels.navajo.resource.http/src/com/dexels/navajo/resource/http/bundle/functions.xml)
    * [twitter](/Dexels/navajo/blob/master/optional/com.dexels.navajo.twitter/src/com/dexels/twitter/functions/twitterfunctions.xml)
  * the `enterprise` repository ...
    * [enterprise.adapters](/Dexels/enterprise/blob/master/enterprise/com.dexels.navajo.enterprise.adapters/src/com/dexels/navajo/enterprise/functions/enterpriseadapterfunctions.xml)
    * [mongo](/Dexels/enterprise/blob/master/enterprise/com.dexels.navajo.mongo/src/com/dexels/navajo/mongo/functions/functions.xml)
  * the `sportlink.library` repository ...
    * [sportlink.adapters](/Dexels/sportlink.library/blob/master/libraries/com.sportlink.adapters/src/com/dexels/sportlink/functions/sportlinkfunctions.xml)
    * [sportlink.financial.functions](/Dexels/sportlink.library/blob/master/libraries/com.sportlink.financial.functions/src/com/dexels/sportlink/financial/functions/sportlinkfunctions.xml)
* Maps / adapters in the bundles in ...
  * the `navajo` repository ...
    * [adapters](/Dexels/navajo/blob/master/server/com.dexels.navajo.adapters/src/com/dexels/navajo/adapter/adapters.xml) 
    * [adapters.eventemitter](/Dexels/navajo/blob/master/server/com.dexels.navajo.adapters.eventemitter/src/com/dexels/navajo/adapter/eventemitter/adapters.xml) 
    * [adapters.resource](/Dexels/navajo/blob/master/server/com.dexels.navajo.adapters.resource/src/com/dexels/navajo/adapter/resource/bundle/adapters.xml) 
    * [birt.push](/Dexels/navajo/blob/master/dev/com.dexels.navajo.birt.push/src/com/dexels/navajo/birt/birtadapters.xml) 
    * [core](/Dexels/navajo/blob/master/core/com.dexels.navajo.core/adapters.xml) 
    * [elasticsearch](/Dexels/navajo/blob/master/optional/com.dexels.navajo.elasticsearch/src/com/dexels/navajo/elasticsearch/impl/adapters.xml) 
    * [resource.http](/Dexels/navajo/blob/master/server/com.dexels.navajo.resource.http/src/com/dexels/navajo/resource/http/bundle/adapters.xml) 
    * [resource.sftp](/Dexels/navajo/blob/master/server/com.dexels.navajo.resource.sftp/src/com/dexels/navajo/resource/sftp/impl/adapters.xml) 
  * the `enterprise` repository ...
    * [enterprise](/Dexels/enterprise/blob/master/enterprise/com.dexels.navajo.enterprise/src/com/dexels/navajo/adapter/core/enterprisecoreadapters.xml)
    * [enterprise.adapters](/Dexels/enterprise/blob/master/enterprise/com.dexels.navajo.enterprise.adapters/src/com/dexels/navajo/enterprise/adapter/enterpriseadapters.xml) (in enterprise)
    * [enterprise.entity](/Dexels/enterprise/blob/master/enterprise/com.dexels.navajo.enterprise.entity/src/com/dexels/navajo/enterprise/entity/adapters/adapters.xml)
    * [enterprise.firebase](/Dexels/enterprise/blob/master/enterprise/com.dexels.navajo.enterprise.firebase/src/com/dexels/navajo/enterprise/firebase/adapters/firebaseadapters.xml)
    * [enterprise.hazelcast](/Dexels/enterprise/blob/master/enterprise/com.dexels.navajo.enterprise.hazelcast/src/com/dexels/navajo/hazelcast/adapters/hazelcastadapters.xml)
    * [enterprise.pubsub](/Dexels/enterprise/blob/master/enterprise/com.dexels.navajo.enterprise.pubsub/src/com/dexels/navajo/enterprise/pubsub/adapter/pubsubadapters.xml)
    * [enterprise.soap](/Dexels/enterprise/blob/master/enterprise/com.dexels.navajo.enterprise.soap/src/com/dexels/navajo/enterprise/soap/soapadapters.xml)
    * [mongo](/Dexels/enterprise/blob/master/enterprise/com.dexels.navajo.mongo/src/com/dexels/navajo/mongo/adapter/mongoadapters.xml)
  * the `sportlink.library` repository ...
    * [sportlink.adapters](/Dexels/sportlink.library/blob/master/libraries/com.sportlink.adapters/src/com/dexels/sportlink/adapters/sportlinkadapters.xml)
    * [sportlink.comp](/Dexels/sportlink.library/blob/master/libraries/com.sportlink.comp/src/com/dexels/sportlink/comp/adapters/adapters.xml)
    * [sportlink.fifa.connect](/Dexels/sportlink.library/blob/master/libraries/com.sportlink.fifa.connect/src/com/dexels/sportlink/fifa/connect/adapters/fifaconnectadapters.xml)
    * [sportlink.financial.adapters](/Dexels/sportlink.library/blob/master/libraries/com.sportlink.financial.adapters/src/com/dexels/sportlink/financial/adapter/bundle/adapters.xml)
    * [sportlink.optimizepool](/Dexels/sportlink.library/blob/master/libraries/com.sportlink.optimizepool/src/com/dexels/optimization/adapter/adapters.xml)

[Go to Table of contents](#table-of-contents)