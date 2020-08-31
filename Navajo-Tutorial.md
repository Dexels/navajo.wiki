# Table of contents:
* [Declarations](#declarations)
* [Conditions](#conditions)

# Declarations
- __Parameters__:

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
        <!-- if param exists already use it's current value, otherwise take value from query -->
        <expression condition="?[/@Param3]" value="[/@Param3]"/>
        <expression value="$columnValue('param3')"/>
    </param>
  ```
  ``` xml
    <param name="Param4">
        <expression condition="?[/Input/Param4] AND !IsEmpty( [/Input/Param4] )" value="[/Input/Param4]"/>
        <expression value="null"/>
    </param>
```



