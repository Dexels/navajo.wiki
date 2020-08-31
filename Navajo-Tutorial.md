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

