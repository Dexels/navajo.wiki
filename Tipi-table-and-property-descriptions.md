# Tipi table and property descriptions

## Tipi table
Since columns in tipi table reflect properties of an array message, it might be nice to automatically pick up on the property descriptions for use as column headers. This is now possible, with some caveats. 

The new mechanism is only used if the column tag does not specify the label.

* The service that the table is listening to, needs to have been run.
* The array message that the table is listening to, needs to have either a definition message or an array_element message result specifying the property with a description.

This means that the webservice supplying the array message needs to be built for this possibility.
The following is an example webservice specifying the definition message. This also works if the query is run but has zero results.
```
<map.sqlquery datasource="[/@DbDatasource]" username="[/@DbSchema] + '/' + [/@DbPassword]" condition="?[/SearchResult/ActivityObjectId] AND (!?[/Activity/Clear] OR [/Activity/Clear] == false)">
        <!-- array containing activities that have been inserted that share DayFrom and ActivityType -->
        <sqlquery.query>
    <!-- snip -->
        </sqlquery.query>
        <sqlquery.addParameter value="[/SearchResult/ActivityObjectId]"/>
        
        <param name="ActivityCount">
            <expression value="$rowCount"/>
        </param>                 
        <message name="InsertedActivities" type="array">
            <sqlquery.resultSet>
                <property name="ActivityId" type="integer" direction="out" description="Activiteitscode">
                    <expression value="$columnValue('activityid')"/>
                </property>
       <!-- snip -->
            </sqlquery.resultSet>
        </message>
    </map.sqlquery>
    <!-- empty InsertedActivities message -->
    <message name="InsertedActivities" type="array">
        <message name="InsertedActivities" type="definition">
                <property name="ActivityId" type="integer" direction="out" description="Activiteitscode"/>
     <!-- snip -->
        </message>
    </message>    
    <message name="Result">
        <property name="ActivityCount" type="integer" direction="out">
            <expression condition="?[/@ActivityCount]" value="[/@ActivityCount]"/>
            <expression value="0"/>
        </property>
    </message>    
</navascript>
```
