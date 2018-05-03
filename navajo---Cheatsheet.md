## Conditions
Conditions can be used in all statements e.g. validations, parameters, properties, sqlMap and more.

Conditions can contain:
* SingleValueQuery: e.g. SingleValueQuery('_transactionContext_: _query_', _parameters_ ) == '1'
* ==, != , >=, <= , ! , > , < : these can be used in almost all situations where a condition is being made. Exception is the Query where you should use the ascii signs e.g. \&gt; for >
* AND, OR are used to add multiple conditions

## Validations
Validations are being processed before any other part of the navascript is (even **before the debug** statements). You can create a Validation check by writing:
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

## Declarations
- __Parameters__:
  Parameters can be referred to by writing *[/@ParamName]*. To change the value of the param you need to the same main construction of the param (You don't need to ). A param is not allowed to be null, when using that param in comparison with another another value through a function.
  ``` xml
    <!-- Parameters can have an if-else construct like the one in the following example -->
    <param name="ParamName">
        <!-- condition if [/@IsTrue] is true then its sets the Variable true -->
        <expression condition="[/@IsTrue]" value="true"/>
        <!-- Else it will set it to false -->
        <expression value="false"/>
    </param>
  ```
 Referencing:
 ``` xml
    [/@ParamName]
 ```

- __Properties__
  Properties can only exist within messages. Referring to the message is done by *[/MessageName/PropertyName]*.
  ```xml
    <message name="MessageName">
      <property name="PropertyName" direction="[in|out]" type="">
        <expression condition="" value=""/>
        <expression value=""/>	 
      </property>
    </message>
  ```


## SqlMap
The SqlMap is used to retrieve information form the database. Different connections to databases can be chosen. To find the one you need its best to check the *resources.xml* file.
``` xml
<map.sqlquery>
  <!-- This is with reusing the TransactionContext if there is an existing one available -->
  <sqlquery.datasource condition="!?[/TransactionContext/TransactionContext]" value="'sportlinkkernel'"/>
  <sqlquery.transactionContext condition="?[/TransactionContext/TransactionContext]" value="[/TransactionContext/TransactionContext]"/>
    <param name="TransactionContext">
      <expression value="$transactionContext"/>
    </param>

  <!-- Query option one -->
  <sqlquery.query value="[/@Query]"/>
  <!-- Query option two -->
  <sqlquery.query xml:space="preserve">
    <!-- Here can be a sql query -->
    SELECT element
    ,      element2 AS testing
    FROM   table
  </sqlquery.query>

 	<!-- This is to create a message from the sql map -->
  <message name="MessageName">
    <!-- sqlquery.resultSet loops over the resultSet of the query if this is not used you will only get one result out of the query -->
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

## Looping mechanisms
There are two types of messages the ones that are incoming (saved to the in-doc) and the outgoing (saved to the out-doc) ones. It is possible to loop over either of these messages in different ways.

### In-doc Looping
``` xml
<map.arraymessage>
  <field name="emptyMaps">
    <!-- the reference contains the message name you want to loop over -->
    <map ref="/MessageName">
        <!-- Your work can be done here -->
    </map>
  </field>
</map.arraymessage>
```
### Out-doc Looping
When calling another webservice it is possible to write the response message to the outdoc of the current webservice. This is done by using *append* with or without *appendTo*.

__Append__ contains the message name of the outgoing message of the called webservice that should be appended to another message.

__AppendTo__  contains the message name the message of the called webservice should be append to.

A __messagePointer__ can be used to get the references to the message and its elements. To retrieve the properties stored in the messagePointer *$property( 'PropertyName' )* is necessary.

The out-doc looping mechanism only works on array-messages! To test this you can write an  array-message and loop over it.

``` xml
<!-- This is the example to loop over the out-doc message after saving it to it by calling another webservice -->
<map.navajomap>
  <navajomap.createproperty name="'/MessageName/PropertyName'" value="[/@ParamName]" />
  <navajomap.callwebservice name="'pathName/WebserviceName'" append="'/'" appendTo="'/'"/>
  <!-- append adds message from webservice to where the web service is used  whereas appendTo copies the message to another format -->
  <navajomap.messagePointer value="'/MessageName'" />
  <debug value="'NrOfMatchesFound: ' + Size( $messages )"/>
</map.navajomap>


<map.joinmessage>
<joinmessage.join message1="'/[MessageNameToLoop]'" ignoreSource="[true/false]" type="'[inner/outer]'" surpressProperties="'PropertyName1;PropertyName2'" orderby="'PropertyName, PropertyName1'"/>
    <message name="MatchPersons">
        <map ref="resultMessage">
	    <!— Here you can loop over the message -->

	</map>
    </message>
</map.joinmessage>

```

# Helpful functions
## SingleValueQuery
A SingleValueQuery can only return one value from the Query as the name suggests. Therefore it is not possible to show more than one element or row from the query.

``` xml
  SingleValueQuery('sportlinkkernel: SELECT element FORM table WHERE param = ? ', [/@Parameters])
  <!-- Other way to write the Query -->
  SingleValueQuery([/@TransactionContext], 'SELECT element FORM table WHERE param = ? ', [/@Parameters])
  <!-- It is also possible to make all the arguments into parameters -->
  SingleValueQuery([/@TransactionContext], [/@ParamQuery], [/@Parameters])

```
# Debug

Sometimes it is necessary to stope the code from running for debugging. E.g. when you have one available dossier, that has all the requirements set to test it properly, and it should not be closed, due to the loss of your testcase otherwise.

``` xml
<break/>
```
The break can have a condition as well so it only breaks when that certain condition is true.

To be able to write some debug statements to the console it is necessary to write something like:

``` xml
<debug value="'This is the available test ' + [/@ParamName]" />
```

It is possible to also write variables inside the debug statement. The debug doesn't work  if there is a validation that is triggered inside the webservice. This is because the validations go even before the debug's can be written to the console. In such a case it is possible to set *debug=true* inside the navascript tag to see all the incoming messages as well as the outgoing messages. To just see one of those messages (either incoming or outgoing) it is possible to set the debug to either *request* for incoming statements or *reponse* for outgoing messages.

# Helpful files
In the following parts are useful files written down which can help to e.g. figure out where the different connections go to.

## General
  - __lazytreelistener.properties__ - contains the webservice -> called when right clicking in a tree view
  - __navajo/functions/functions.xml__ - contains available functions
  - __navajo/adapter/adapters.xml__ - contains which information can be used for which map
  - __resource.xml__ - db connections


## Client
  - __ProcessGetUI__ - shows which tabs will be shown for which union or under which condition they will be shown
  - __validations.properties__ - contains all validation codes
  - __menulabels.properties__ - contains label names -> used to find the action in menuaction
  - __menuaction.properties__ - connects the labels with the different actions eg.: web services

## Club
  - __mymenu.xml__ - shows the menus of the club
  - __start.xml__ - here all the screens have to be defined for when they will be called
