Introduction

Navajo Entity Services are a special kind of Navajo Services with a different lifecycle and purpose. Navajo Entity Services or short Entities can be use to model your domain. An entity model in Navajo is similar to a domain model in OO or a entity-relation model in relational databases. Entities support inheritance on the message and property level, (multiple and composite) keys and property references to other entities.

Entity Services are developed just like normal services, i.e. they can also be written in Navascript or any other script language that is supported by the Navajo runtime. 
The difference is:

1. Entity services contain exactly 1 message with optional sub(array)messages. The message defines the entity.
2. Entity services define operations on the defined entity. Operations are derived from the REST model: GET, PUT, POST, DELETE and HEAD for querying, inserting, updating, deleting and describing an entity.
3. Entity services are parsed when Navajo is started and when an entity service is changed. An entity definition model is constructed in memory.

The message and properties that defines the entity supports have a number of different attributes compared to normal messages and properties. The name of the message defines the name of the Entity.
A message support the "extends" attribute to define a super entity:
````
<message name="Person" extends="navajo://Mammal"/>

```
<navascript xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="http://www.navajo.nl/schemas/navascript.xsd">
	<operations>
		<operation entity="MatchForm" service="mongo/ProcessQueryMongo" method="GET">
			<message name="__Mongo__">
				<property name="Datasource" type="string" value="mongodwf" />
			</message>
		</operation>
		<operation entity="MatchForm" service="mongo/ProcessModifyMongo" method="POST">
			<message name="__Mongo__">
				<property name="Datasource" type="string" value="mongodwf" />
			</message>
		</operation>
		<operation entity="MatchForm" service="mongo/ProcessDeleteMongo" method="DELETE">
			<message name="__Mongo__">
				<property name="Datasource" type="string" value="mongodwf" />
			</message>
		</operation>
		<operation entity="MatchForm" service="mongo/ProcessInsertMongo" method="PUT">
			<message name="__Mongo__">
				<property name="Datasource" type="string" value="mongodwf" />
			</message>
		</operation>
	</operations>
	<message name="MatchForm" type="simple">
		<property direction="in" name="MatchId" key="true,auto" length="24" type="integer" description="Wedstrijdnummer" />
		<property direction="out" name="HomeTeamId" type="integer" />
		<property direction="out" name="AwayTeamId" type="integer" />
		<property direction="in" name="HomeScore" length="24" type="integer" description="Score thuisteam" />
		<property direction="in" name="AwayScore" length="24" type="integer" />
		<map.codedropdown datasource="'sportlinkkernel'" emptyOption="true" name="'DisciplineStatus'" language="'nl'"
			typeOfCode="'DISCIPLINE_MATCH_STATUS'" direction="'in'" selectedValue="'-1'" description="'Stakingsreden'">
			<field name="removeSelections">
				<expression value="'IR;WNO;WOV;ADB;ADO'" />
			</field>
			<field name="useCache">
				<expression value="'MATCHFORM_DISCIPLINE_STATUS'" />
			</field>
		</map.codedropdown>
	</message>
</navascript>
```