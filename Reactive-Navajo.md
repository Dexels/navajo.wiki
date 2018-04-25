## Reactive Scripts in Navajo

Over the last period of time I have built a reactive version of Navajo scripts. It is by no means ‘complete’, but I do think it starts to be useful to get some input. The core tech is pretty solid*, but there are some language design decisions I’m not at all sure about, but the language itself can be changed very easily.

It is not supposed to replace navascript (or scala for that matter), it’s just another tool to address certain problems.

The primary reason for reactive scripts was performance: A reactive script can often do the same thing with less resources, but over time I have grown fond of the functional style of programming.

### Why?

#### Memory usage

If I query a large result set, the whole thing must fit in memory, and then the response document also gets created in memory. This strains the application servers in itself (a sizeable part of the memory usage is request and response Navajo objects), and it limits the size of the result set. 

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
		<stream messageName="Club" isArray.eval="true"/>
	</source.mongo>
</reactive>
```

A reactive script has an optional ‘reactive’ top level tag, and reside in the ‘reactive/’ folder of a navajo project.
The top level tag contains one or more ‘source.*’ tags. If there is just one top level source, you can omit the reactive tag, so it could look like:

```xml
<source.mongo resource="mongoreplicate" collection="Club" operation="find">
	<param name="query">{}</param>
	<stream messageName="Club" isArray.eval="true"/>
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
You can supply an expression as an attribute, if you append ‘.eval’ to the attribute name:
```xml
<reactive>
	<source.mongo resource.eval="'mongoreplicate'">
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

