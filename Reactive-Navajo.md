## Reactive Scripts in Navajo

Over the last period of time I have built a reactive version of Navajo scripts. It is by no means ‘complete’, but I do think it starts to be useful to get some input. The core tech is pretty solid*, but there are some language design decisions I’m not at all sure about, but the language itself can be changed very easily.

It is not supposed to replace navascript (or scala for that matter), it’s just another tool to address certain problems.

The primary reason for reactive scripts was performance: A reactive script can often do the same thing with less resources, but over time I have grown fond of the functional style of programming.

### Why?

#### Memory usage

If I query a large result set in NavaScript, the whole thing must fit in memory, and then the response document also gets created in memory. This strains the application servers in itself (a sizeable part of the memory usage is request and response Navajo objects), and it limits the size of the result set. 

Right now we limit the number of elements in a Navajo array to 10000, just to avoid blowing up an app server because of an enthusiastic query.
If we want bigger result sets, we need to do work arounds (like querying straight into a binary or something), and that greatly complicates further processing.

So for example, if I query 10000 rows from some data source, it will create 10000 record objects, then create 10000 array message elements, and only when the whole script is done it will start streaming the data to the client.

This is inefficient, as  in most cases we could save time by starting to stream data to the client much earlier, and save memory by not putting the entire result set in memory at the same time.

If we want to do this, we do have to make some sacrifices:
 - In regular Navajo, we can change anything we want in the response for as long as the script runs. If we stream data to the client, we can only change it until we’ve streamed it to the client.

 - Error handling can be harder. If we encounter an error while running, we can’t easily ‘throw’ and exception and return a HTTP 500 error or something, as we are already streaming results. We can’t totally hide this effect for clients, so we do need to be careful if we rewrite a script as being reactive. It might start streaming a response, encounter an error and abort half way through. The client should be aware of that and make a decision on how to deal with this situation.

#### Thread usage
We block a lot of threads now. Every time we run a script, whenever we need to wait for network traffic to a client, a database or basically anything external, that thread is blocked. It still consumes quite a bit of memory and CPU. With all the power of modern servers, each server still can have only a few hundred threads. 

#### Cancellation
In classic blocking code it is really difficult to cancel something. Take the following example:
 - We call a service
 - The service queries a database, and starts retrieving a (big) data set
 - .. but the client drops its connection for whatever reason

In our ‘classic’ situation, our script will continue doing everything and crash when trying to write the result set back to the client.

Reactive scripts can propagate the ‘cancel’ to the source. In this case, when the connection is dropped, it can inform the database that it can stop retrieving data.

Again, when everything is running smooth this seems an academic edge case, but when the load is high and networks get saturated it degrades much more gracefully.

#### Reactive Streams
The reactive Navajo scripts are based on reactive streams API’s. 
Reactive streams is a project (originally ported from dotnet) to make working with non blocking data sources a bit easier.

The fundamental difference between a script and a stream is that a script is a series of instructions that we follow sequentially:

A script would do for example (very much pseudo code):
 $> Query database
 $> For each row:
	- add output row to response
 $> write response to client

I assume this is pretty familiar: It will move through these ‘instructions’ sequentially, and loop over every row.

A (reactive) stream would do something like this:

 $> Query database | transform row to output row | write to client

(if you understand my unix pipe ‘|’ usage)

This will build the pipeline, and activate it. The pipeline will run until 1) the source (the database) has no more data to give and completes, or 2) the sink (the client) indicates that it is no longer interested in data.
There is no notion of sequential instructions, but there is a notion of sequential processors on an ‘assembly line’

It seems similar, but it does require a change in thinking. Some things you can easily do in a script but not in a reactive stream, and some things that are impossible in a script are easy in a stream.

Decent intro to reactive streams in Java, it’s worth a read:
https://dzone.com/articles/what-are-reactive-streams-in-java

### Examples
```xml
<reactive>
	<source.mongo resource="mongoreplicate" collection="Club" operation="find">
		<param name="query">{}</param>
		<stream messageName="Club" isArray:="true"/>
	</source.mongo>
</reactive>
```

A reactive script has an optional ‘reactive’ top level tag, and reside in the ‘reactive/’ folder of a navajo project.
The top level tag contains one or more ‘source.*’ tags. If there is just one top level source, you can omit the reactive tag, so it could look like:

```xml
<source.mongo resource="mongoreplicate" collection="Club" operation="find">
	<param name="query">{}</param>
	<stream messageName="Club" isArray:="true"/>
</source.mongo>
```
#### Source
A source tag is something that will emit zero or more messages, followed by an indication that that that source is done (or an error)

A source takes parameters, this example, a mongo source (source.mongo) takes resource (string), collection (string), operation (string) and query (string)
#### Parameters
You can specify parameters in four ways: 

(For this example, I’ll omit the other parameters.)

You can supply a string literal as a xml attribute

```xml
<reactive>
	<source.mongo resource="mongoreplicate">
	</source.mongo>
</reactive>
```
You can supply a child tag called ‘param’, and add the string literal as xml content:
```xml
<reactive>
	<source.mongo>
		<param name="resource">mongoreplicate</param>
	</source.mongo>
</reactive>
```
You can supply an expression as an attribute, if you append ‘:’ to the attribute name:
(It gives a sort of Pascal like style to the language)
```xml
<reactive>
	<source.mongo resource:="'mongoreplicate'">
	</source.mongo>
</reactive>
```
You can supply a child tag called ‘param.eval’ and add an expression as xml content
```xml
<reactive>
	<source.mongo>
		<param.eval name="resource">'mongoreplicate'</param>
	</source.mongo>
</reactive>
```
The resources are generally the same as the others in Navajo. So right now for SQL, MongoDB and Kafka you can use all the datasources you are used to using. 

The expression language is the same one as in Navajo and Tipi, you can use all the keywords and functions.

If you are using string literals you’d generally use option 1 or 2 (I created it to not always need the single-quotes-within-double-quotes as we have in Tipi)

For short params I’d say use an attribute, for long ones (or ones that contain quotes) use a child tag.
#### Other type of sources
At this time, the following sources exist:

 - sql: A query to a sql database
 - mongo: A query to a mongo database
 - single: One or more empty messages 
 - input: A stream of input. (Will be addressed later)
 - topicsubscriber: A subscription to a kafka topic

I'd like to explain the single source, as we'll be using it often in examples. It takes an optional 'count' (by default 1) parameter that indicates how many items it will emit. It will emit empty messages. I'll get back to the 'single' source after I've introduced transformers.

### Type
All sources have a type. This is a different kind of type than the regular ‘string, integer etc.’ type. This types are a bit more on macro level.

The most common one, at this time all sources emit those is:

##### Msg
The most common one, all sources (for now) emit those. A message source is a source of 0 or more immutable messages (Instances of the ImmutableMessage class). Like a JSON object, each message can have named properties of all the types known to Navajo (except binaries), named sub-messages, and named lists of submessages.

##### Singlemessage
One single message. Not zero, not more than one. Matters for some of the transformers, we will use it in the reducer. For the rest, it is the same as a Msg

##### Event
A stream of message events. An event is a streamed version of a message. The best way to look at this as xml tags. For example a message has a start event and an end event. 
A message with a submessage will have the following events:

 - [messagestart name=outer]
 - [messagestart name=inner]
 - [messageend]
 - [messageend]

There are other events, these are the types:

```java
public enum NavajoEventTypes {
	MESSAGE_STARTED,
	MESSAGE,
	ARRAY_STARTED,
	ARRAY_ELEMENT,
	ARRAY_DONE,
	NAVAJO_DONE,
	NAVAJO_STARTED,
	ARRAY_ELEMENT_STARTED,
	MESSAGE_DEFINITION_STARTED,
	MESSAGE_DEFINITION,
	BINARY_STARTED,
	BINARY_CONTENT,
	BINARY_DONE
}
```
With those we can reproduce any Navajo object. (Note that properties and selections are contained in MESSAGE or ARRAY_ELEMENT, and any header elements are contained in NAVAJO_STARTED. Methods are contained in NAVAJO_DONE

It is important to realize that ordering is crucial.

#### Eventstream
A stream of event streams. A bit meta, but if I call a service (reactive or not) I get back a stream of events. The ‘msg.call.eventstream’ transformer returns these, I’ll get to that later.

#### Data
A piece of binary data, without any wrapping or context, modeled by a byte array.

### Transformers
Let’s get back to our example:
```xml
<reactive>
	<source.mongo resource="mongoreplicate" collection="Club" operation="find">
		<param name="query">{}</param>
		<stream messageName="Club" isArray:="true"/>
	</source.mongo>
</reactive>
```
The next tag you see is a transformation. Transformations change the stream in some way. In this case, it transforms the message stream from mongodb (with the ‘json style’ messages), and transforms it into ‘TML style’ events.
Transformers take parameters in exactly the same way as sources, so by using attributes (optionally ending with ‘:’ if they need to be evaluated as an expression, or by param / param.eval sub tags)
The 'stream' transformer only works on 'Msg' style streams, and will always will return a event type stream. If the types mismatch, the stream will generate a compilation error before starting.

For the stream transformer you need to supply a name for the message and whether it is an array message or not. Again, the typing is strong, so if a required parameter is missing, a parameter type is wrong, or an unsupported parameters is supplied, the compiler will throw an error before starting.

Let's do a few simple examples:
```xml
<source.single>
	<stream messageName="Result" isArray:="false"/>
</source.single>
```
This creates *one* empty message, and returns it as a single message (not an array) named 'Result':

```xml
<tml>
   <header>
      <transaction rpc_name="reduce/single" rpc_usr=""/>
      <callback/>
      <client/>
   </header>
   <message name="Result">
   </message>
</tml>
```
Let's make *two* messages, and return an array:
```xml
<source.single count:="2">
	<stream messageName="Result" isArray:="true"/>
</source.single>
(If we stream two messages, but we transform it into a non-array message, it will only show the first)
```
Result:
```xml
<tml>
   <header>
      <transaction rpc_name="reduce/single" rpc_usr=""/>
      <callback/>
      <client/>
   </header>
   <message name="Result" type="array">
      <message name="Result" index="0" type="array_element">
      </message>
      <message name="Result" index="1" type="array_element">
      </message>
   </message>
</tml>
```
Let's add something into the messages:
```xml
<source.single>
	<set SomeString="Monkey" AnInteger:="1+1" AnUpperCaseString:="ToUpper('uppercase')"/>
	<stream messageName="Result" isArray:="false"/>
</source.single>
```
The set mapper will change the empty message to contain a string ('Monkey' is a string literal so it is simple added as SomeString="Monkey". The other two properties are evaluated through the expression parser, as it is added as ':='.

The result is:
```xml
<tml>
   <header>
      <transaction rpc_name="reduce/single" rpc_usr=""/>
      <callback/>
      <client/>
   </header>
   <message name="Result">
      <property name="AnUpperCaseString" type="string" value="UPPERCASE"/>
      <property name="AnInteger" type="integer" value="2"/>
      <property name="SomeString" type="string" value="Monkey"/>
   </message>
</tml>
```


#### Performance
The script that queried mongodb before is an example of what you can do with a reactive script. You could code this in a regular script without any problem, but the server will simply run out of memory (at least for a large union). It essentially downloads the entire club collection from MongoDb into memory and transforms it to XML.

We could run this using curl:
```bash
frank@MacBook-Frank-2:~$ curl -H "X-Navajo-Service:mongobasic" -H "X-Navajo-username:ROOT" -H "X-Navajo-password:R20T" localhost:9090/stream/KNVB >output
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100  120M    0  120M    0     0  7168k      0 --:--:--  0:00:17 --:--:-- 8186k
```
This basically downloads the entire club collection from the KNVB, and returns 120M of XML data. This is something you can not do with a regular script, it would completely cripple the application server, but the reactive script runs fine and spits out the data in a few seconds. You could also try to run this script form the tester.js in Navajo, but that will simply make your browser run out of memory.

This is nice as a demo, but nobody wants a 120M XML file, lets add another transformer:

```xml
<reactive>
	<source.mongo resource="mongoreplicate" collection=“Club” operation="find">
		<param name="query">{}</param>
		<take count:="10"/>
		<stream messageName="Club" isArray:="true"/>
	</source.mongo>
</reactive>
```
I’ve added the ‘take’ transformer. The ‘take’ transformer will accept the supplied number of items, and then signal the source that it should stop emitting, so this transformer will emit the first 10 documents from this query.

The ‘count’ parameter should be an integer, and you can configure transformers exactly the same way as sources. In this case though, you can’t use a string literal as it is not a string, so you should use some kind of expression.

Again the name ‘take’ means that the take operator takes messages and emits messages.

Remember that it does not query everything and throws away everything beyond the first 10, it will actively cancel the source. If the source will respect that or not depends on the implementation of the source though. If you build a naïve source that just keeps on emitting the ‘take’ transformer will discard them, but you might waste a lot of resources.

Generally though, this should be pretty efficient, nearly as efficient as propagating the ‘take’ to the database, in this case by using ‘limit’ in mongodb.

I've implemented some transformers that seemed useful to me, and I try to use the same names as the ones defined in the Reactive Streams library [http://reactivex.io/documentation/operators/take.html]. Browsing this documentation is useful getting used to the concepts and language.

#### Mappers
Let’s introduce another class of operator: the mapper.
```xml
	<source.mongo resource="mongoreplicate" collection="Club" operation="find">
		<param name="query">{}</param>
		<deleteAll name="Dispensation"/>
		<msg.stream.event messageName="Club" isArray:="true"/>
	</source.mongo>
```

I’ve added the ‘deleteAll’ mapper. A mapper is like a transformer, but only affects one message at the time, and it will always take a message and supply a message.

The ‘deleteAll’ mapper deletes a sub message from each message that passes through.

Mappers are pretty easy to make (essentially a message->message function) and I haven’t put in a lot of effort to make them complete or intuitive. Right now there following exist:
set,setkv,store,delete,deleteAll,rename,dump,saveAll,save,store

I’ll get back later on the more exotic ones.

Again, you can configure parameters in the same way as sources or transformers

It is important to understand the difference between a mapper and a transformer, as it can be a bit subtle. A transformer affects the stream, a mapper affects the items of a stream.

By extension, a transformer could also affect the messages inside the stream, but a mapper only has a perspective of one message at a time, and every input message results in exactly one output message.

That said, in many situations you can use them interchangeably: In a source you can mix transformers and mappers freely (In reality, the compiler will create a 'single' transformer around every mapper)

Another example, now a different data source, a SQL data source:
```xml
	<source.sql resource="default">
		<param name="query">select * from ORGANIZATION</param>
		<stream messageName="Organization" isArray:="true"/>
	</source.sql>
```
It’s pretty much the same. The query language is obviously different, and the collection and operation isn’t needed, but for the rest it is completely compatible.

### Binary data
Reactive scripts can also return binary data directly, without encoding it as base64 and wrapping it in XML. It does require the client to be cool with it though, and check the Content-Type of the response before trying to parse it as XML.

```xml
<reactive mime="text/csv;UTF-8">
   <source.sql resource="sportlinkkernel">
	<param name="query">select * from ORGANIZATION where ACTIVEENTITY=1 AND NAME like ?</param>
	<param.eval>[Organization/Name]</param.eval>
	<take count.eval="[/Organization/MaxCount]"/>
	<csv columns="SHORTNAME,TYPEOFORGANIZATION,ORGANIZATIONID,NAME" labels="meh" delimiter=","/>
   </source.sql>
</reactive>
```
It queries a mongo database in this case, and uses the ‘csv’ transformer.
The CSV transformer has output type ‘binary’, and because it is the last transformer of the source, it means that the effective output type of the source is now binary, and it will simply stream that to the client.

To add some metadata, you can add a mime type to the top level, so the client knows what’s coming based on the response header.

#### Reducing
Until now, we've only addressed situations where we handle one message at a time, but sometimes we need to do an operation that spans multiple messages.

The simplest example of this would be to count the number of items from a row. That number isn't depending on one item, it depends on all of them.

A simple example:
```xml
<source.single count:="10">
	<reduce>
		<save to="Count" value:="[@Count] + 1" />
	</reduce>
	<set Total:="[@Count]" />
	<stream messageName="Result" isArray:="false"/>
</source.single>
```
We start with creating 10 empty messages. We offer all those messages to the 'reduce' transformer. The reduce transformer will not emit anything until the input is completed.

The mappers inside the reducer (in this case 'save') have access to another message, the 'accumulator'. I've mapped it to the 'param message' of Navajo. This accumulator message carries over between the messages, and you can write to them using the 'save' mapper. You can read from it using param expressions ('[@Count]').

Results in this TML:
```xml
<tml>
   <header>
      <transaction rpc_name="reduce/testreduce" rpc_usr="ROOT"/>
      <callback/>
      <client/>
   </header>
   <message name="Result">
      <property name="Total" type="integer" value="10"/>
   </message>
</tml>
```

Let’s do a bit more hard-core example. Until now, we only had one source, but sometimes we’d like to combine sources. I’ll use two SQL sources now, but we can mix and match any kind of data source.

```xml
	<source.sql resource="sportlinkkernel">
		<param name="query">select * from ORGANIZATION</param>
		<mergeSingle>
			<source.sql resource="sportlinkkernel">
				<param name="query">select * from ORGANIZATIONATTRIBUTE WHERE ORGANIZATIONID = ?</param>
				<param.eval>[ORGANIZATIONID]</param.eval>
				<reduce>
					<save to:=“[ATTRIBNAME]" value:="[ATTRIBVALUE]"/>
				</reduce>
			</source.sql>
			<store name="Attributes"/>
		</mergeSingle>
		<msg.stream.event messageName="Club" isArray:="false"/>
	</source.sql>
```
The outer source queries the ORGANIZATION table, and for each element, we do another query and merge those. (Note that in the wild you’d just do one single query and join the tables, but for now pretend these are different data sources)

Note the ‘reduce’ transformer. The reduce transformer takes a stream of messages, and when the source has terminated it emits a single message. In most of the reactive streams model, there is not really a notion of mutable state. We have all kind of operators, something goes in, something goes out, but nothing really mutates.

But if you think about it, that is something we want now: We want to take the stream of ORGANIZATIONATTRIBUTE records, and condense it into one single message. So as the records stream in, we need to remember the ones that came before.

Before I'll get into this one, I want do do a slightly simpler example.

```xml
<source.mongo  resource="mongoreplicate" collection="Club" operation="find" query="{}">
	<reduce>
		<save to="Count" value:="[@Count] + [InsertCount]"/>
	</reduce>
	<set Total:="[@Count]"/>
	<stream messageName="Counted" isArray:="false"/>
</source.mongo>
```
In a nutshell: Query the club collection, and count the number of clubs (again, you could simply do a count in the database, but that isn't the point now)



According to Mozilla:
```
The reduce() method applies a function against an accumulator and each element in the stream (from left to right) to reduce it to a single value.
```


```xml
<reduce>
	<save to:=“[ATTRIBNAME]" value:="[ATTRIBVALUE]"/>
</reduce>
```




