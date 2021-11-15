# Introduction

Navajo support Server Side State by leveraging Navajo Work Flows. A Navajo Work Flows is based on the concept of a Finite State Machine. Within a State, the work flows can execute 0 or more Navajo services. A State transition is defined using Navajo Triggers. A Navajo Trigger can react on several types of events. Most importantly on Service events: before- and after Service events. Hence, a Navajo Service can trigger another Navajo Service. Furthermore, clock time events and passed time events are supported.

# Workflow concept 

**Schematic overview**

![](https://github.com/Dexels/multimedia/blob/main/navajo/workflows/workflow_overview.png)

A **workflow** consists on the highest level of **states**, **transitions** and **tasks**. A workflow is started if one of the transitions defined in the `init` state is activated. The transition brings the workflow into a new state (nextstate) that defines another set of transitions and a set of tasks that is performed upon entering this new state. A special state is the `null` state that marks the end of a workflow.
 
A **state** has an `id`. The id defines the name of the state.

A **transition** is a triplet:
* **trigger**: Triggers can be defined on various events, when a trigger 'fires' the transition condition is evaluated.
* **condition**: A condition is a boolean expression that can evaluate specific event parameter(s). Only when condition is true the transition is activated. An empty condition defaults to true.
* **nextstate**: This defines the name of the state that will be entered upon activation of the transition.

A **task** specifies a Navajo service that is executed upon entering a new workflow state. It consists of
* A _mandatory_ navajo **service**
* An _optional_ **navajo** doc to use as a request: `request` or `response` as a result of the Navajo Trigger that activated the states' transition.
* An _optional_ **forcesync** flag (`true` or `false`) to specify whether the task needs to be performed synchronously or asynchronously.
* An _optional_ **aspectstyle** attribute that specifies what should be done with the original response of the triggering After Navajo. If it is `response:replace` the original response is replaced by the response of this task. Note that this can only happen when forcesync is set to `true`.

A **trigger** is always performed synchronously. Hence entering a state upon a trigger event is synchronous. 
Possible triggers are:
* Before Navajo. Will fire before a specific Navajo service is executed. 
* After Navajo. Will fire after a specific Navajo service is executed. 
* Time based. Will fire a specific time(s). 
* DB operation based. Will fire after specific DB operations (insert, delete, update). 

Navajo triggers: `navajo|beforenavajo:[navajo service]`

# Workflow definitions

An example workflow
```xml
<workflow onException="error">
        <state id="init">
                <transition trigger="navajo:relation/InsertPerson"
                        condition="[/Some/Parameter] == true" nextstate="insert" />
                <transition trigger="navajo:relation/InsertActivity"
            condition="[/Some/Activity] != 'standing'" nextstate="insertactivity" />
                <transition trigger="navajo:vla/DeleteActivity"
                        condition="[/Some/Activity] != ''" nextstate="delete" />
        </state>
        <state id="insert">
                <transition trigger="immediate" nextstate="null" />
                <task service="implementation/InsertThisPerson" navajo=".:request" aspectstyle="response:replace" />
        </state>
        <state id="insertactivity">
                <transition trigger="immediate" nextstate="null" />
                <task service="implementation/InsertAnActivity" navajo=".:request"  />
        </state>
        <state id="delete">
                <transition trigger="immediate" nextstate="null" />
                <task service="implementation/DeleteThisActivity" />
        </state>
        <state id="error">
                <transition trigger="immediate" nextstate="null" />
        </state>
</workflow>
```
# Querying Work Flow instances

A Work Flow instance can be queried using the <map.tribalworkflow/> adapter. The adapter can supports querying a single work flow instance, as well as querying multiple instances.

### Example
```
<navascript>
   <map.tribalworkflow>
		<field name="definition">
			<expression value="'checknewmember'" />
		</field>
		<field name="listProperties">
			<expression>
                           StatusInfo=global:StatusInfo,
                           OrganizationId=global:OrganizationId,
                           OrganizationName=blocked:request:/Club/OrganizationName,
                           LastName=blocked:request:/MemberData/LastName
                        </expression>
		</field>
                <message name="Workflows">
                        <map ref="workFlows"/>
                </message>
    </map.tribalworkflow>
</navascript>
```