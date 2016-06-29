NavajoMap offers multiple mechanisms to pass messages on. Functions such as sendThrough, useCurrentOutDoc, useCurrentMessages, append and appendTo can all be used to achive this. 'sendThrough' and 'useCurrentOutDoc' are coarse-grained functions which basically copy the entire input or output document - similar to the append="/" construction. This obfuscates the dependencies between services. In order to pass on only those messages which are really required, one can use the 'useCurrentMessages' and 'copyInputMessages' functions. This page will illustrate their use.

### sendThrough ###
The entire current input navajo is copied to the request of the to-be-called webservice. 
Optionally, additional properties can be added using the createproperty construction: 
```xml
<map.navajomap sendThrough="true">
        <navajomap.createproperty name="'/ExtraMessage/Property'" value="'SomeAdditionalValue'"/>
        <navajomap.callwebservice name="'testscript'" />
    </map.navajomap>
```

### useCurrentOutDoc ###
The entire current output navajo is copied, and used as input for the request to the to-be-called webservice.

### sendThrough and useCurrentOutDoc ###
A combination of the above options.
Quite usefull when calling another navajomap which needs the current indoc and whatever you add through include files or something else.
This setup is pretty common for Mongo style webservices, so you can include the datasource, collections message and do the rest as desired.

### useCurrentMessages ###
This function, which expects a comma-seperated String as value, copies messages from the current OUTPUT document to the to-be-called webservice. When 'useCurrentOutDoc' is used with the intention of passing these messages on, this function can be used as an alternative.

### copyInputMessages ###
This function, which expects a comma-seperated String as value, copies messages from the current INPUT document to the to-be-called webservice. It is an alternative to using 'navajomap.createproperty' (which needs to be called for each property) or using the CopyMessage adapter.

### appendTo ###
Set this to the message path to which the result of the called service needs to be appended. Always used in conjunction with append().

### append ###
This property can be used to retrieve a specific message from the resulting webservice call. If set to "/",  the entire result will be appended to the current output message pointer. If this is set to an empty string, the result of the webservice call will replace the current output document.

## Example ##
To illustrate their usage, consider the following example. It consists of three webservices, test1-3.

#### test.xml ####
```xml
<message name="testxml1"> 
    <property description="prop1 test1" name="prop1" value="abc" type="string"/>
    <property description="prop2 test2" name="prop2" value="def" type="string"/>
</message>
<map.navajomap useCurrentMessages="'testxml1'" >
    <navajomap.callwebservice name="'test2'" append="'/testxml2'" appendTo="'/'"/>
</map.navajomap>
```
Test.xml defines a message 'testxml1'. Using NavajoMap, we call the test2 webservice. We pass our defined message 'testxml1' on, using 'useCurrentMessages'. From the test2 service, we append the 'testxml2' message to our root output document.

#### test2.xml ####
```xml
<message name="testxml2"> 
    <property description="prop3 test2" name="prop3" value="ghi" type="string"/>
    <property description="prop4 test2" name="prop4" type="string">
        <expression value="[/testxml1/prop2]"/>
    </property>

<map.navajomap copyInputMessages="'testxml1'">
    <navajomap.callwebservice name="'test3'" append="'/testxml3'" appendTo="'/testxml2'"/>
</map.navajomap>
```
Test2 defines a new message, 'testxml2', and also expects a 'testxml1' message as input. When the test3 service is called, the input testxml1 messages is passed on. Furthermore, we append the output of the 'testxml3' message from test3 to our 'testxml2' messages. 

#### test3.xml ####
```xml
<message name="testxml3">
    <property condition="[/testxml1/prop1] == 'abc'" description="prop5 test3" name="prop5" value="ywz" type="string"/>
    <property condition="[/testxml1/prop1] == 'def'" description="prop6 test3" name="prop6" value="ywz" type="string"/>
</message>
```
Finally test3 defines a 'testxml3' message, with two properties. The properties have a condition, where the value of /testxml1/prop1 is checked. 

#### Output ####
The output when calling test is:
```xml
<message name="testxml1" type="simple">
    <property description="prop1 test1" name="prop1" value="abc" length="" type="string"/>
    <property description="prop2 test2" name="prop2" value="def" length="" type="string"/>
</message>
<message name="testxml2" type="simple">
    <property description="prop3 test2" name="prop3" value="ghi" length="" type="string"/>
    <property description="prop4 test2" name="prop4" value="def" length="" type="string"/>
    <property description="prop5 test3" name="prop5" value="ywz" length="" type="string"/>
</message>
```
