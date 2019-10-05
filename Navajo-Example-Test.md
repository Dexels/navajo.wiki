## Navajo Test
Navajo Test is a suite of tests that we can run against the Navajo Example application. 
We could obviously run it against any other system as well, but live systems are trickier to make assertions about, as the actual data will be in motion.

Because we know exactly what data is in the example application, it is pretty easy to make assertions about results.

To do that we use a language / framework called Karate, a Java variant of Cucumber, a general purpose testing language.

It is specially designed to test remote API's over HTTP, and it 'natively' speaks JSON and XML.

This definitions look something like this:

```cucumber
Feature: Test a basic navajo service

  Background:
    * def baseUrl =  'http://navajo:8181'
    * def username = 'exampleuser'
    * def password = 'secretpassword'
    * def tenant = 'Tenant1'
    { username: 'admin', password: 'admin' }
    * def navajoAuth = call read('basic-auth.js') { username: #(username), password: #(password) }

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
There are some decent tutorials out there for Karate, I'll only go through this on a high level.

The 'Background' part is a reusable part that gets called before every test. After that you can define one or more test. In short, we define a URL, add some headers, assert that the return code is 200, and then do some assertions about the response body.

The result looks something like this (the actual result is quite a bit longer):

```json
{
  "Actor" : [ {
    "Id" : "1",
    "FirstName" : "Penelope",
    "LastName" : "Guiness"
  }, {
    "Id" : "2",
    "FirstName" : "Nick",
    "LastName" : "Wahlberg"
  }, {
    "Id" : "3",
    "FirstName" : "Ed",
    "LastName" : "Chase"
  }]
}
```

Let's look at the final line of the test:

```
 And match each response.Actor == {Id: '#notnull', FirstName: '#regex [A-Z][a-z]+', LastName: '#regex [A-Z][A-z-]+'}
```

The last line asserts that the response has an array field Actor, and then that for every element:

- There is a field 'Id'
- There is a FirstName with a certain regex
- There is a LastName field with a certain regex

For running tests against TML scripts, we need to use xpath expression to make asserts about the responses. Looks like this:

```
  And match response //tml//message//message[@index='0']//property[@name='title']//@value == 'Chamber Italian'
```
So with these simple tests we have tested the basic functionality of quite some aspects of Navajo

- The HTTP Listener
- Some Authentication
- Navajo Document
- SQLMap
- Entities


I suggest building some of the following scenarios:
- NavaScript blocks
- Joins
- Includes


Some are a bit more challenging:
- MailMap / Commons mail map (we need to integrate with the mailtrap API I guess)
- Pubsub / Kafka integration (that would require us to add a Kafka cluster to the example setup)
- Replication (same)
  