# Automatic testing in Navajo

Now we have fully automatically building demo application (including data) [[Navajo Example]] I've looked into automatic testing a bit. I landed on a framework called Karate, based on Cucumber.
It uses a pretty intuitive language to make assertions about http api calls.

It looks something like this:

```
	Scenario: Test if the navajo tester is available
		Given url baseUrl+"/tester.html"
		* print "Using url: "+baseUrl+"/tester.html"
		When method get
		Then status 200
```

This is pretty much the simplest test: It checks an http endpoint and checks if it indeed returns code 200. In this case it checks if the navajo tester is up.

I wrote a few of these tests, just to see if the navajo server is doing ok.
A pretty useful one seems to be the one that checks the OSGi system console:

```
	Scenario: Test if the system contains unresolved bundles
		Given url baseUrl+"/system/console/status-Bundles"
		When header Authorization = consoleAuth
		When method get
		Then status 200
		And match response !contains 'installed'
		And match response !contains 'resolved'
```

This one checks the bundle status page of the system console, and asserts that no bundles are in the installed or resolved state. As the base container builds and these tests are all run from CI, any screwups in OSGi dependencies will show up here.

So at least we have a sort of sanity check on the server now. We can do a few more.
We can do slightly more sophisticated asserts. Let's call the 'testerapi' endpoint, which will show all available scripts (used by the tester):

```
	Scenario: Test if the navajo tester backend is available
		Given url baseUrl+'/testerapi?query=getscripts'
		When method get
		Then status 200
		And match response == '#[]'
		And match response == '#[_>4]'
```

Similar, but here we see that Karate offers a pretty nice query language to make asserts about the contents of a response if the response is in JSON.

The first one '#[]' asserts that the toplevel node of the response is a JSON node.
The second one asserts that there should be at least four scripts. It is not the most comprehensive test, but it does indicate that is _quite_ likely that this endpoint is working properly.

## Testing scripts

Aside from testing the general condition of the server, I would also like to be able to use these automatic tests to ensure that a navajo service is (and more importantly: keeps) working properly.
For that Karate allows XPath queries on the result.

Let's start by taking the 'ActorList' script:

```
<navascript>
	<message name="ActorList">
		<map.sqlquery datasource="'dvdrental'">
			<sqlquery.query xml:space="preserve">
                SELECT * FROM actor
			</sqlquery.query>
			<message name="Actor" type="array">
				<sqlquery.resultSet>
					<property name="Id" direction="out">
						<expression value="$columnValue('actor_id')" />
					</property>
					<property name="FirstName" direction="out">
						<expression value="$columnValue('first_name')" />
					</property>
					<property name="LastName" direction="out">
						<expression value="$columnValue('last_name')" />
					</property>
				</sqlquery.resultSet>
			</message>
		</map.sqlquery>
	</message>
</navascript>
```

Basic script, queries the postgres database and creates an arraylist of the result:

```
<tml>
   <message name="ActorList">
      <message name="Actor" type="array">
         <message name="Actor" index="0" type="array_element">
            <property name="Id" type="integer" value="1" direction="out"/>
            <property name="FirstName" type="string" value="Penelope" direction="out"/>
            <property name="LastName" type="string" value="Guiness" direction="out"/>
         </message>
         <message name="Actor" index="1" type="array_element">
            <property name="Id" type="integer" value="2" direction="out"/>
            <property name="FirstName" type="string" value="Nick" direction="out"/>
            <property name="LastName" type="string" value="Wahlberg" direction="out"/>
         </message>
         ...
         ...
      </message>
   </message>
</tml>
```

As we control the data, we can simple asserts:

```
	Scenario: Testing regular script:
		* def service = 'movie/ActorList'
		Given url baseUrl+'/navajo'
		Given request <tml><header><transaction rpc_pwd="#(password)" rpc_name="#(service)" rpc_usr="#(username)"/></header></tml>
		When header Authorization = navajoAuth
		And header X-Navajo-Instance = tenant
		And header X-Navajo-Service =  service
		And header X-Navajo-Username = username
		And header X-Navajo-Password = password
		And method post
		Then status 200
		And match response //tml//message//message//message[@index='1']//property[@name='FirstName']//@value == 'Nick'
		And match response //tml//message//message//message[@index='2']//property[@name='FirstName']//@value == 'Ed'
```

We call the service, and assert that the second (index@1) message has a FirstName = Nick, and the third (index@2) has a FirstName = Ed.

The xpath expression isn't exactly beautiful though:

```
//tml//message[@name='ActorList']//message[@name='Actor']//message[@index='1']//property[@name='FirstName']//@value == 'Nick'
```

I don't think anyone wants to write these at scale. Ideally we could write some plugin for Karate that will allow us to use simple TML expressions
Something like [ActorList/Actor@1] == 'Nick' would be much better.

This needs some more thought, input is welcome.

## Entities

Testing entities a bit more palatable, as Karate seems to be a bit more comfortable with JSON.

```
Scenario: Testing an entity:
		Given url baseUrl+'/entity/movie/ActorList'
		When header Authorization = navajoAuth
		And header X-Navajo-Instance = 'Tenant1'
		And header Accept = 'application/json'
		And header X-Navajo-Version = '0'
		And method get
		Then status 200
		And match each response.Actor == {Id: '#notnull', FirstName: '#regex [A-Z][a-z]+', LastName: '#regex [A-Z][A-z-]+'}
```

This entity is the same script, so the result is the same, only in JSON.
Here we have a glimpse of how we can do somewhat fuzzier tests with less hard coding of data.
The asserts we do here:

- Every actor has an 'Id' property that is non-null
- Every actor has a 'FirstName' field which is a capitalized string
- Every actor has a 'LastName' field which is a capitalized string that also can contain dashes and further capitals.

It still would be nice to see how much boilerplate we can remove (in this case, in the 8 lines of the test there are only 2 interesting ones), but this might start to be useful.

For now I have put these tests in a separate repository:

https://github.com/Dexels/navajo-example-test/tree/master/src/test/java/navajo

You can run the tests (assuming your navajo demo app is running locally) using maven:

```
mvn test
```

We're also running these tests in CircleCI:

https://circleci.com/gh/Dexels/navajo.example
