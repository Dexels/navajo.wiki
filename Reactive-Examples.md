### Examples

The structure of a reactive scripts is basically one or more 'pipelines'.
A pipe line is a 'source' element (something that creates messages)

```
|>single()
	->tml(messageName='SingleMessage', isArray=false)
```

The single() function will construct a 'message source'. In this case, a single() source will create exactly _one_ empty message.

After that, the 'tml' transformer will transform all the messages to tml. The tml transformer needs a messageName and a isArray switch, so it knows what name to assign to the message and whether to turn it into an array message.

When we run the above script it will return the following TML:

(To save space, I'll omit the 'headers' from the resulting tml)

```xml
<tml>
   <message name="SingleMessage">
   </message>
</tml>
```

So one, single, empty message.

Let's add something to that message. For that we can use the 'set' transformer. The set transformer will add fields to every message that passes though.

Something like this:

```
|>single()
	->set(name='Jane')
	->tml(messageName='Person', isArray=false)
```

The single() will create one empty message, the set transformer will add a 'name' field with a string type and value 'Jane', and finally the tml transformer will turn it into a simple message named 'Person':

```xml
<tml>
   <message name="Person">
      <property name="name" type="string" value="Jane"/>
   </message>
</tml>
```

Note that this whole pipeline _is_ a tml expression, and we an use any construct or function we like.

```
|>single()
	->set(name=ToUpper('Jane'), BankAccount/balance=ToMoney(10))
	->tml(messageName='Person', isArray=false)
```

Here we used the ToUpper function to capitalize the name, and ToMoney to create a property of type money.
Also, when using 'set', I added a submessage 'BankAccount', which will reflect in the

```xml
<tml>
   <message name="Person">
      <message name="BankAccount">
         <property name="balance" type="money" value="10.00"/>
      </message>
      <property name="name" type="string" value="JANE"/>
   </message>
</tml>
```

So using the combination of single and set we can create pretty much all 'static' messages we want.

Let's get to some dynamic content, for example query a database:

```
|>sql(resource='sportlinkkernel',query='select * from organization where name like ?','Al%')
	->take(2)
	->tml(messageName='Organizations', isArray=true)
```

This introduces a few new features. The 'sql' source will query a database, and emit the result as a message stream. There are two required named parameters: 'resource' and 'query'. I guess those are obvious. Sources and transformers also can take a list of unnamed parameters. For the sql source, the unnamed parameters are used to replace the '?' template variables, very similar to how the SQLMap works.

Secondly, we use the 'take' transformer, with a single unnamed variable. Take will accept the supplied number of messages, and unsubscribe afterwards. So in this case, it is like a 'max' operator on the above query.

```xml
<tml>
   <message name="Organizations" type="array">
      <message name="Organizations" index="0" type="array_element">
         <property name="organizationid" type="string" value="XXXXXX"/>
         <property name="updateby" type="string" value="#XXXXXX"/>
         <property name="name" type="string" value="Alexandria"/>
         <property name="lastupdate" type="timestamp" value="Thu Oct 19 20:47:10 CEST 2017"/>
         <property name="shortname" type="string" value="Alexandria"/>
         <property name="typeoforganization" type="string" value="CLUB"/>
         <property name="activeentity" type="string" value="1"/>
      </message>
      <message name="Organizations" index="1" type="array_element">
         <property name="organizationid" type="string" value="YYYYYY"/>
         <property name="updateby" type="string" value="sandra.berends"/>
         <property name="name" type="string" value="Alverna"/>
         <property name="lastupdate" type="timestamp" value="Thu Sep 20 13:17:46 CEST 2018"/>
         <property name="shortname" type="string" value="Alverna"/>
         <property name="typeoforganization" type="string" value="CLUB"/>
         <property name="activeentity" type="string" value="1"/>
      </message>
   </message>
</tml>
```

If we query mongodb, it works exactly the same.

```
|>mongo(resource='mongoreplicate',collection='Club',operation='find',query='{}')
	->take(10)
	->deleteAll(name='Dispensation')
	->tml(messageName='Club',isArray=true)
```

I'll omit the tml, as it is pretty big, but it contains all submessages you'd expect and those will also be in the generated tml. The take will limit the amount of messages returned, the 'deleteAll' will delete a sub message.

### Integrating with NavaScript

We need to be able to integrate with existing scripts.
An example:

```
|>single()
	->set(SearchName='',
		CityName='amsterdam',
		ShortName='',
		ClubNameName='',
		CommunityName='',
		CommunityId='',
		SportId='',
		DistrictId='%',
		HasIdeal=-1,
		HasLite=-1,
		ShowDissolved=true,
		Union=-1,
		OrganizationId='',
		RegionCode='',
		ClubApplication=-1)
	->tmlstream(messageName='ClubSearch', isArray=false)
	->call(service='club/ProcessSearchClubs',debug=false)
	->flatten()

```

The single and the set create a static piece of input (essentially the contents of the InitSearchClubs webservice). Then the tmlstream operator converts to tml, and then the call the navascript club/ProcessSearchClubs.

The navascript will emit tmlstream and the final flatten transformer will transform tmlstream to tml. I'll explain the different stream types later.

### Using input

All examples we've seen until now, we haven't used any input parameters. Let's change that.
First, in order to use it from the Tester.js interface we need to be able to use methods. We can add methods by adding a header to a reactive script:

```
=>(methods='tutorial/searchorganization')
|>single()
	->set(Name='')
	->tml(messageName='OrganizationSearch', isArray=false)
```

A header starts with =>, and the add some key/value pairs. There are some other possible header attributes, but the methods one here is a comma seperated list of methods.

So when we run this, we get our static piece of tml, along with the method definition:

```xml
<tml>
   <message name="OrganizationSearch">
      <property name="Name" type="string" value=""/>
   </message>
   <methods>
      <method name="tutorial/searchorganization"/>
   </methods>
</tml>
```

Now we can edit the search term in the tester, and invoke the searchorganization script:

```
|>sql(resource='sportlinkkernel'
	,debug=true
	,query='select * from organization where name like ?'
	,[/OrganizationSearch/Name])
		->take(2)
		->tml(messageName='Organizations', isArray=true)
```

I use the unnamed variable [/OrganizationSearch/Name] to refer to the input document. The leading slash is important! With a leading slash we refer to the 'global' input document. If we'd omit the leading slash, we would be refering to the message that the transformer is processing.

Let's make it a bit more concrete:

```
|>single()
	->set(name='Jane')
	->set(uppername=ToUpper([name]))
	->tml(messageName='Person', isArray=false)
```

We create a single message, and add a 'name' property.
Now in the second 'set' transformer, we refer to the 'name' property, simply by using a tml path (_without leading slash_).

```xml
<tml>
   <message name="Person">
      <property name="name" type="string" value="Jane"/>
      <property name="uppername" type="string" value="JANE"/>
   </message>
</tml>
```

Back to the input parameters: When we use the leading slash to address the input document.
This works fine, but it does limit us on a fundamental level. The absolute paths implies that the whole input document is in memory. For simple cases like we've seen here, this is completely fine.

But perhaps the input stream is huge. For example, if the input is a huge stream of thousands pf messages. In that case, we'd like to receive the input messages 'one at a time'

We've got a dedicated source for that, called 'input'. It can be used for single messages as well as array streams, but the obvious use case is for the latter, as only there we get any memory footprint advantage.

```
|>input()
	->set(multipliedbytwo=[number]*2)
```

This example will stream to all input messages, extract the number property, multiply it by to, and append it as a new property named 'multipliedbytwo'

It is important to realize that this strict will start running _before_ the input has been parsed. Therefore, the 'global' input paths won't work if you have an 'input' source, as the input hasn't been parsed yet. In the future we might be able to comprimise a bit by allowing access to different messages based on their order, but I'd like to have a concrete use case first.

### Pipes

So what if we want to call another reactive script from a reactive script? What is the reactive counterpart of the 'navajomap'?
Fortunately for reactive scripts it is a little easier than regular scripts, as everything is read-only.

Take a look at this 'pipe' operator:

```
|>single(count=5,debug=true)
	->set(number=[@index])
	->pipe(service='input')
	->tml(messageName='Result',isArray=true)
```

We create a few static messages (I'll explain the '[@index]' in detail later in the State messages section. For now, the [@index] expression will resolve to the 'serial number' of the message. So the first message will have a property: number=0, the second one number=1 etc.) and we pass this stream to another service called input using the 'pipe' transformer, and we get back the result of that service.
Finally, we convert it into tml.

If we use a very simple implementation of the 'input' service (the same as we used before in the previous section):

```
|>input()
	->set(multipliedbytwo=[number]*2)
```

It will take the numbers emitted from the source and emit the transformed messages.

The result (abbreviated a bit...):

```xml
<tml documentImplementation="SAXP">
   <message name="Result" type="array">
      <message name="Result" index="0" type="array_element">
         <property name="number" type="integer" value="0"/>
         <property name="multipliedbytwo" type="integer" value="0"/>
      </message>
      <message name="Result" index="1" type="array_element">
         <property name="number" type="integer" value="1"/>
         <property name="multipliedbytwo" type="integer" value="2"/>
      </message>
      <!-- ommitted the rest -->
   </message>
   <operations/>
</tml>
```

### Inserting Data

Until now, we talked about transformers in the sense that we use a stream of messages and we 'modify' those messages in some way, like add or remove a property.
Transformers can do more ambitious things. The message stream going into a transformer doesn't need to have anything to do with the message stream going out.

For example, we can use a transformer to insert messages into a database.

```
|>single(count=6)
	->set(name='Joe'+[@index],BankAccount/balance=ToDouble([@index]))
	->sqlinsert(resource='sportlinkkernel'
		,query='INSERT INTO TESTEXAMPLE VALUES (?,?)'
		,[name]
		,[BankAccount/balance]
	)
	->flattenmsg()
	->tml(messageName='Inserted', isArray=true)
```

Here we create a few messages with a little bit of data, and then pass it to the 'sqlinsert' transformer, which takes, just like the sql source component, a named resource, a named query and a list of unnamed parameters.

The sqlinsert produces a stream of 'update count' messages.

### Stream types

TODO Make a reference about all types of

### Binaries

We can use binary transformers to convert message streams while still streaming:

Take a look at this example:

```
|>single(count=6)
	->set(name='Joe'+[@index],BankAccount/balance=[@index])
	->csv(delimiter=',',[name],ToString([BankAccount/balance]))
```

We create a few messages, and then we pass it to the csv transformer. The csv transformer transforms a message stream, and takes a named string parameter 'delimiter', and a list of unnamed parameters that represents the columns to include into the csv. In this case, '[name]' and 'ToString([BankAccount/balance])'. We need the ToString because all columns need to be of string type.

### Reducing & State messages

Some of the transformers can store state.
