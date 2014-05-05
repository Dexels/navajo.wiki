To pass on a complete message through NavajoMap, there are two structures: useCurrentMessages and copyInputMessages. This page will illustrate their use.

### useCurrentMessages ###
This attribute, which expects a comma-seperated String as value, allows to pass on messages from the current OUTPUT document to the to-be-called webservice. It is an alternative to using 'useCurrentOutDoc', which effectively passes on All messages. 


### copyInputMessages ###
This attribute, which expects a comma-seperated String as value, allows to pass on messages from the current INPUT document to the to-be-called webservice. It is an alternative to using 'navajomap.createproperty' (which needs to be called for each attribute) or the CopyMessage adapter. 

## Example ##
To illustrate their usage, consider the following example:
test.xml:
```xml
        <message name="testxml1"> 
                <property description="prop1" direction="out" name="prop1" value="abcdef" type="string"/>
                <property description="prop2" direction="out" name="prop2" value="klm" type="string"/>
                <message name="testxmlsub1">
                        <property description="prop1" direction="out" name="prop1" value="abcdef" type="string"/>
                </message>
        </message>

        <map.navajomap useCurrentMessages="'testxml1'" >
                <navajomap.callwebservice name="'test2'"  append="'/'" appendTo="'/'"/>
        </map.navajomap>

```

test2.xml:
```xml
<message name="testxml2"> 
                <property description="prop3" direction="out" name="prop3" value="klm3" type="string"/>
                <property description="prop4" direction="out" name="prop4" value="klm3" type="string"/>
        </message>

        <message name="finaltest">
        </message>

        <map.navajomap copyInputMessages="'testxml1/testxmlsub1'">
                <!-- navajomap.createproperty name="'/testxml1/prop1'" value="[/testxml1/prop1]" />
                <navajomap.createproperty name="'/testxml1/prop2'" value="[/testxml1/prop2]" /> -->
                <navajomap.callwebservice name="'test/test3'"  append="'/'" appendTo="'/finaltest'"/>
        </map.navajomap>
```

test3.xml:
```xml
<message name="Testxml3">
       <property description="testProperty1" direction="out" name="testProperty1" value="xyz" type="string"/>
       <property description="testProperty2" direction="out" name="testProperty2" value="ywz" type="string"/>
</message>


<message name="TestMessage2" condition="[/testxmlsub1/prop1] == 'abcdef'">
       <property description="testProperty3" direction="out" name="testProperty3" value="ywz" type="string"/>
```
</message>