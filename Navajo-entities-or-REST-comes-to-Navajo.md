The entities endpoints are intended to provide an easier endpoint to create API's on top of navajo services, using the REST model. If we want to integrate our service with external parties, REST is often easier to explain than using plain Navajo scripts.

The endpoint has auto generated documentation, and a JavaScript based testing client, for example,

`http://localhost:8181/entityDocumentation/movie`

in the case of the [navajo-demo](/Dexels/navajo-demo) repository.


## Introduction

Navajo Entity Services are a special kind of Navajo Services with a different lifecycle and purpose. Navajo Entity Services or short Entities can be use to model your domain. An entity model in Navajo is similar to a domain model in OO or a entity-relation model in relational databases. Entities support inheritance on the message and property level, (multiple and composite) keys and property references to other entities.

## Defining Entities

Entity Services are developed just like normal services, i.e. they can also be written in Navascript or any other script language that is supported by the Navajo runtime. 
The difference is:

1. Entity services contain exactly 1 message with optional sub(array)messages. The message defines the entity.
2. Entity services define operations on the defined entity. Operations are derived from the REST model: GET, POST, PUT, DELETE and HEAD for querying, inserting, updating, deleting and describing an entity, respectively.
3. Entity services are parsed when Navajo is started and when an entity service is changed. An entity definition model is constructed in memory.

The message and properties that defines the entity supports have a number of different attributes compared to normal messages and properties. The name of the message defines the name of the Entity.
A message support the "extends" attribute to define a super entity:

```
<message name="Person" extends="navajo://Mammal"/>
```

In the above example a Person entity is defined. The person entity extends (inherits properties/messages) from a Mammal entity. 

A key property can is defined by the "key" attribute:

```
<message name="Person" extends="navajo://Mammal">
   <property name="PersonId" type="string" key="true,auto"/>
</message>
```

The PersonId property is a key for the Person entity and it is a generated key, i.e. it is NOT necessary to pass the PersonId property for an insert (POST) since it is generated.
For all other requests, a key is still a key, which means that for a PUT or for a DELETE it should be necessary,

An entity can have multiple keys. An entity also support composite keys. A composite key is defined by adding an additional id to the key attribute:

```
<message name="Person" extends="navajo://Mammal">
   <property name="PersonId" type="string" key="true,auto"/>
   <property name="FirstName" type="string" key="true,id=UniquePerson"/>
   <property name="LastName" type="string" key="true,auto,id=UniquePerson"/>
   <property name="DateOfBirth" type="date" key="true,auto,id=UniquePerson"/>
</message>
```

The FirstName, LastName and DateOfBirth properties define a composite key for the Person entity. The fact that those properties define a composite key follows from the id value in the key attribute: they share the same 'UniquePerson' id.

Since an Entity Service is a full fledged Navajo Service we can also use e.g. a dropdown adapter to populate selection properties:

```
<message name="Person" extends="navajo://Mammal">
   <property name="PersonId" type="string" key="true,auto"/>
   <property name="FirstName" type="string" key="true,id=UniquePerson"/>
   <property name="LastName" type="string" key="true,auto,id=UniquePerson"/>
   <property name="DateOfBirth" type="date" key="true,auto,id=UniquePerson"/>
   <map.codedropdown datasource="'sportlinkkernel'" emptyOption="true" name="'TypeOfPerson'" language="'nl'"
			typeOfCode="'PERSON_TYPE'" direction="'in'" selectedValue="'-1'"/>
</message>
```

Furthermore, you can define references to other entities. The reference properties can be used by an "entity browser" to browse an entity graph:

```
<message name="Person" extends="navajo://Mammal">
   <property name="PersonId" type="string" key="true,auto"/>
   <property name="Mother" type="string" reference="navajo://Person/PersonId"/>
   <property name="Father" type="string" reference="navajo://Person/PersonId"/>
</message>
```

It is also possible to define required properties. Required properties are checked when inserting a new entity. Required properties are also defined using the key attribute. If a property is not a key but is required you can use it as follows:
```
<message name="Person" extends="navajo://Mammal">
   <property name="PersonId" type="string" key="true,auto"/>
   <property name="Mother" type="string" reference="navajo://Person/PersonId"/>
   <property name="Father" type="string" reference="navajo://Person/PersonId"/>
   <property name="LastName" type="string" key="false,required"/>
</message>
```
In this example the property LastName is a required property. If it does not exist when creating a new Person entity an exception is thrown. (This is soon going to be deprecated, indicating that a property is required can be done with the subtype attribute, see subtype section below)

## Subtype
Additional features of a property/message can be described in the subtype attribute. Currently there are two subtype keys supported, see the example below:
```
<message name="Person" extends="navajo://Mammal">
   <property name="PersonId" type="string" key="true,auto" subtype="nullable=false"/>
   <property name="Mother" type="string" reference="navajo://Person/PersonId"/>
   <property name="Father" type="string" reference="navajo://Person/PersonId"/>
   <property name="LastName" type="string" subtype="nullable=false"/>
   <property name="Gender" type="string" subtype="nullable=false,enum=Male;Female;Unknown"/>
   <message name="Photo" subtype="nullable=true">
      <property name="Hash" type="string" subtype="nullable=false"/>
   </message>
</message>
```
The subtype key nullable works for both properties and messages. The default value for a property is true (the value might be null), the default value for a message is false (by default the message is to be expected).

The subtype key enum works only for properties and defines the set of allowed values for the property. This key works in combination with the nullable key.

Adding these to the automatic entity documentation is left as exercise for the reader.

More subtype keys may be added in the future.

## Operations

An entity service may contain 0-4 operation definitions for each of the GET, PUT, POST and DELETE operations. The HEAD operation (describing the entity) is always implicit.

Operations can be defined in Navascript:

```
<navascript>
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
		<property direction="in" name="MatchId" key="true" type="integer"/>
		<property direction="out" name="HomeTeamId" type="integer" />
		<property direction="out" name="AwayTeamId" type="integer" />
       </message>
</navascript>
```

Each operation is 'mapped' onto a Navajo Service that implements the operation for the entity. Optionally a message can be defined that is passed automatically to service implementing the operation. This is convenient for configuration specific information. In the example above, we use Mongo for persistence. Therefore, we can resort to 'generic' operation implementations since Mongo persistence is supported by Navajo out-of-the-box. For e.g. Oracle persistence either specific Navajo services have to be implemented or a generic Navajo/Relational layer can be created. 

Navajo Entities can be access via a special Navajo/REST servlet. For GET operations this is very easy:
```
http://navajoserver/entity/MatchForm?MatchId=32429
```
Also Navajo entities can be accessed via Navascript using a special entity adapter:
```
<navascript>
	<map.entity entity="'MatchForm'">
		<entity.createproperty name="'MatchId'" value="32429" />
		<entity.get append="'/'" />
	</map.entity>
</navascript>
```
The entity adapter behaves similarly as the navajomap adapter. The main difference is that the entity adapter does not use the callwebservice method but instead support these five methods:
entity.get, entity.insert, entity.update, entity.delete and entity.describe
Also note that when creating a property you do not have to specify the message name: if it is omitted, the entity name is implicitly appended.

Inserting an entity is also very simple:
```
<navascript>
	<message name="MatchForm">
		<property name="MatchId">
			<expression value="9999999"/>
		</property>
		<property name="HomeTeamId">
			<expression value="4123421"/>
		</property>
                <property name="AwayTeamId">
			<expression value="55244"/>
		</property>
	</message>
	<map.entity useCurrentOutDoc="true" entity="'MatchForm'">
		<entity.insert/>
	</map.entity>
</navascript>
```

## Entities for REST style architecture

REST is a architectural style that assumes that everything can be modelled as entity. Also it assumes that each unique entity has a unique URI associated with it. Each entity can be manipulated solely by using standard HTTP methods: GET, PUT, POST, DELETE and HEAD. That's it.

Using Navajo Entities for modelling tangible real world entities is obvious. However, using Entities for modelling intangible concepts is less obvious. A typical example is a search service. Creating a Navajo Service to perform a search is simple, but using a Navajo Entity to model a search seems incompatible.
By assuming that a search service is also an entity that can be uniquely addressed, i.e. has a unique name with key properties that can be used for defining search parameters, it materialises:

```
<message name="SearchPerson">
    <property name="FromAge" type="integer" key="true,optional,id=search"/>
    <property name="ToAge" type="integer" key="true,optional,id=search"/>
    <property name="LastName" type="integer" key="true,optional,id=search"/>
    <message name="Persons" type="array">
        <message name="Persons" type="definition">
           <property name="PersonId" type="string" reference="navajo://Person/PersonId"/>
        </message>
    </message>
</message>
```

The SearchPerson entity has a single composite key, 'search', that consists of three properties. Each of the properties in the composite key are optional. An SearchPerson entity can be uniquely addressed:
```
http://navajoserver/entity/SearchPerson?FromAge=25&ToAge=30
```
or
```
http://navajoserver/entity/SearchPerson?LastName=Jansen&ToAge=50
```
In search result is modelled using the Entity. In this case an array message Persons that will be populated with message elements containing a property PersonId. The PersonId property refers to a Person Entity using the reference attribute.

## Entity documentation
At the `/entityDocumentation` servlet, a live-generated documentation page is available which lists the available operations, and their in- and output.

### Comments
It's possible to add a description to an operation, to describe its use and possible side-effects to the API user. To do so, add a `description=""` attribute to your operation. The description will be shown in the documentation.

Furthermore it's possible to add descriptions to properties of your entity. For example, to specify the date format for a birthdate field. Use the `description=""` attribute of the property to add it to the documentation.

## Entity mapper
Entities are exposed to the outside world using an entity-mapper. This allows you to write an entity once, and expose it at multiple endpoints.

For each desired endpoint, create a directory in the scripts-entity directory. In this directory, create a xml file that must end with 'entitymapping.xml'. It's possible to give a prefix to clarify which entitymapping it concerns. The entitymapping.xml file uses the TML structure, with a single array message 'entities'. For each exposed entity, it should contain an array_element.

### Example
Consider we have a Person entity. We define this entity at scripts/entity/definitions/Person.xml.
We want to offer this Person entity in two different API's, at <server>/entity/service1/Person and <server>/entity/service2/Person.
To to so, create two mapping files:
* scripts/entity/service1/person-entitymapping.xml
* scripts/entity/service2/person-entitymapping.xml

The contents of these mapping files will then be:
```xml
<tml>
  <message name="entities" type="array">
    <message name="entities" type="array_element">
      <property name="entity" value="definitions/Person" />
    </message>
  </message>
</tml>
```

You can check the result at the entity documentation pages:
* <server>/entityDocumentation/service1
* <server>/entityDocumentation/service2

Both should now offer the Person operations.

Note that the mapper can be bypassed (both for documentation and entity calls) using the `developer=true` URL parameter.

## Practical issues

### Output of POST/PUT
It is undefined what the output of a POST/PUT operation must be. If the result of a POST or PUT operation contains the entity message, this will be used as output. It is up to the script developer to construct a reasonable output.
If the entity message cannot be found, a GET operation is attempted. If this succeeds, it will be used as output. 

### Output format
Use the HTTP Accept header to indicate your desired output. At the moment of this writing the following formats are supported:
* application/json
* application/xml
* application/tml

You can override this format by adding a trailing "`.<format>`" to the entity part of your URL (e.g. ` entity/service1/Person.xml?PersonId=a`. 

### Etag caching
The API uses the [HTTP Etag](http://en.wikipedia.org/wiki/HTTP_ETag) field for caching. The Etag field is added as an extra message in the output (`/__Entity__/ETag`). Furthermore, the HTTP Etag header is set in the reply. 
This Etag can be supplied in later GET, PUT and DELETE operations. Using the if-match header (in case of a PUT/DELETE), or if-none-match (in case of a GET):
- GET: a matching etag results in HTTP Status 304 – not modified
- PUT/DELETE: a non-matching Etag results in HTTP status 412 – precondition failed


In case of GET, using the Etag field reduces bandwith usage. In the case of PUT/DELETE, the checking of the Etag ensures that if there has been any change on the resource in question since you last performed a GET, your modification operation will fail.

Currently, the Etag field is not mandatory in PUT/DELETE operations, although its usage is encouraged.

**Open Issues**

Use separate folder for entity declarations, same way as we separate folders for workflows.

Tips/options:
- use ?ignoreKeys=true in extends (extends="navajo://replicate/Person?ignoreKeys=true") to skip keys