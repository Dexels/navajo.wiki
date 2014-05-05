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
                <property description="prop1" direction="out" name="prop1" value="abc" type="string"/>
                <property description="prop2" direction="out" name="prop2" value="def" type="string"/>
        </message>
        <map.navajomap useCurrentMessages="'testxml1'" >
                <navajomap.callwebservice name="'test2'"  append="'/'" appendTo="'/'"/>
        </map.navajomap>
```

test2.xml:
```xml
<message name="testxml2"> 
                <property description="prop3" direction="out" name="prop3" value="ghi" type="string"/>
                <property description="prop4" direction="out" name="prop4" value="jkl" type="string"/>
        </message>

        <map.navajomap copyInputMessages="'testxml1'">
                <navajomap.callwebservice name="'test3'"  append="'/'" appendTo="'/'"/>
        </map.navajomap>
```

test3.xml:
```xml
<message name="TestMessage1" condition="[/testxml1/prop1] == 'abc'">
       <property description="prop5" direction="out" name="prop5" value="ywz" type="string"/>
</message>
<message name="TestMessage2" condition="[/testxml1/prop2] == 'abc'">
       <property description="prop6" direction="out" name="prop6" value="ywz" type="string"/>
</message>
</message>

```
