## Declarations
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
Parameters can be referred to by writing *[/@ParamName]*. To change the value of the param you need to use the same main construction of defining the param. 
 Referencing:
 ``` xml
    [/@ParamName]
 ```

