# Navajo Overview

## Adapters

TODO list adapters

## Functions

TODO list functions

## Globals

Globals can be defined in the application.properties files. There can be multiple files (for different tenants) and the global names can be prefixed by a deployment name. (More on that in the multi tenancy / multi deployment section)

## Multi Tenancy

The purpose of multi tenancy is to run navajo services within a single server for different 'customers', but with largely the same code base.

There are several reasons why this is desirable;

- Infrastructure costs. If you have many low-traffic customers, running a single instance for every customer is expensive in terms of hosting and of cognitive operational overhead. If we want resilience, so we run two or more instances, this problem is even worse.
- It is desirable to run exactly the same code and update all instances identically, so the complexity of running many similar but not identical code bases can easily get out of hand.
- There might be small exceptions where different tenants have different code in their scripts. Using multi-tenancy we can just define those scripts to be 'tenant specific'. In that case, a specific tenant can get a different version of a script, and the other tenants get the regular version.

Multi tenancy affects four aspects of a Navajo service:

### Multi Tenant variables

We can define global variables (immutable global string typed variables) inside the application.properties file in the settings/ folder.

In this file we can define values available to all tenants, like this:

``` ini
GlobalValue=MyValue
```

In a script we can address this value like this:

```xml
<param name="SomeProperty">
    <expression value="[/__globals__/GlobalValue]"/>
</param>
```

If we want to have a global variable that is different from tenant to tenant, we can put it into a file called application.properties its tenant specific folder:
settings/[tenant]/config

If a global is defined both globally and inside a tenant, the tenant will take precedence for that tenant.

When you see a slash ('/') inside a property key in a application.properties file, it is a deployment specific global. We will discuss that in the deployment section.

### Multi Tenant: Tenant Masters
Sometimes we want to run multiple clusters for the same tenant. For example, one 'private' cluster that processes mission critical requests, and another 'public' one, that serves internet traffic. If for whatever reason the public cluster has stability issues (ddos, or simply too much traffic), we'd like our mission critical private cluster to keep running.

For certain triggers we want to make sure that they only fire once. For example, if I have a workflow with a time-trigger, which fires every hour, I would only want *one* cluster to perform that, and in this case I'd suggest the private cluster.

Or, another scenario, we have multiple tenants, but we do want to run them on their own infrastructure. So we could have an application with two tenants, say Tenant1 and Tenant2, in a single code base.

To run them, we want to run two clusters: Tenant1Cluster and Tenant2Cluster. 
They run the exact same code, but we'd like the Tenant1Cluster to perform the workflows for Tenant1 and the the Tenant2Cluster to perform the workflows for Tenant2.

We configure that with the TENANT_MASTER environment variable. As a value you can supply a comma separated list of tenant names.
Every tenant should have *one* cluster that has it as tenant master.


### Multi Tenant Resources

External resources are remote services like databases, email services, blob stores etcetera. We define those inside the resources.xml file.
Either use the global one (inside the config/ folder) or a tenant specific folder: settings/[tenant]/config

Typically different tenants have different data sets, so they point to different database instances (or schema's)

### Multi Tenant Scripts

In general, scripts are tenant independant, and all tenants run the same code (even though globals might be different and obviously the contents of databases might be different).
In certain cases it might be desirable to have exceptions to this. For example, all tenants want to handle a script a certain way, only one tenant wants to do something different.
In that case, we can create a new script with the suffix '_[Tenant]' and then only for that tenant that script will be used.
So for example if we have a script 'SendMailConfirmation.xml' we can create a script 'SendMailConfirmation_Tenant1.xml'
All tenants will use the former service, except Tenant1, which will use the latter.

### Multi Tenant Workflows

Workflows reside in the 'workflows' folder inside navajo. There is one 'commons' map, these workflows apply to all tenants, and every tenant can have its own folder (with the same name as the tenant), which will only apply to that tenant

TODO Persistent and non-persistent workflows -> Persistent workflows require persistent shared store

## Multi Deployments

A similar (but pretty much orthogonal) notion to tenants are deployments. A navajo instance runs as exactly one deployment.
Deployments exist to be able to run the *exact* same code in different phases of development.

For example, we have a test instance and a production instance. Obviously we'd like to use different databases for those to cases. But once we are done testing and we want to put this version in production, we'd like to just do that, and not need to edit all the database addresses, which will conflict every time and can be error prone and dangerous.

Also if we are sending email from our application we //probably// don't want to send actual emails to people from our testing system. We probably want to use a 'fake' email endpoint (like mailtrap.io) to test our email functionality. Once again, this is not something we want to be 'editing' every time we want to move code to production.

Multi deployments do not affect code (so scripts and workflows), only resources and globals.

For resources, we use the deployment tag:
[Resource in example](https://github.com/Dexels/navajo.example/blob/master/navajo/config/resources.xml "link to example resources")
Any resources that are not in the current deployment will be completely ignored.

For globals, we can optionally encode the deployment into the property key.
So for example, in an application.properties file:

Global that affects every deployment:

``` ini
SomeGlobal=MyValue
```

Globals that depend on the deployment:

``` ini
test/DatabaseUser=my_test_database_username
production/DatabaseUser=my_production_database_username
```

In a script we can address this value like this:

```xml
<param name="DatabaseUser">
    <expression value="[/__globals__/DatabaseUser]"/>
</param>
```

If the deployment is production, it will resolve to 'my_production_database_username', if the deployment is test, it will resolve to 'my_test_database_username'

## Multi Deployment Resources

The Navajo resource resolution will parse the global resources.xml file and any tenant specific resources.xml files. Then it will generate OSGi configuration objects.

Let's take a look at an example in the navajo.example repository:

```xml
<message name="dvdrental">
    <property name="type" value="postgresql"/>
    <property name="url" value="jdbc:postgresql://postgres:5432/dvdrental"/>
    <property name="port" value="5432"/>
    <property name="username" value="postgres"/>
    <property name="password" value="mysecretpassword"/>
    <property name="min_connections" type="integer" value="1"/>
    <property name="max_connections" type="integer" value="100"/>
</message>
```

The only 'special' field here is 'type'. The rest can be any property of any type (at least from the perspective of the resource manager).

This will create an OSGi configuration object (text taken from the OSGi webconsole) with factory PID: 'navajo.resource.[type]', so in this case 'navajo.resource.postgresql', and it simply puts all the properties inside the configuration object.

So if we look in the configuration manager:

``` ini
PID = navajo.resource.postgresql.5b41e217-891c-4af5-acb9-d948b0854a26
  Factory PID = navajo.resource.postgresql
  BundleLocation = Unbound
  deployment = develop
  max_connections = 100
  min_connections = 1
  name = dvdrental
  navajo.uniqueid = jdbc:postgresql://postgres:5432/dvdrental|postgres
  password = mysecretpassword
  port = 5432
  service.factoryPid = navajo.resource.postgresql
  service.pid = navajo.resource.postgresql.5b41e217-891c-4af5-acb9-d948b0854a26
  url = jdbc:postgresql://postgres:5432/dvdrental
  user = postgres
```

So apart from some OSGi appended extra attributes, it is an exact mirror of the xml snippet.
So the OSGi runtime will see if there is a component with the name of 'navajo.resource.postgresql' (the Factory PID) instantiate one for every one of these configuration objects, and inject the configuration data to this instance.

And you can make any configuration option you want. If there is no component accepting this configuration object, there won't be an error, there is simply no component that responds to it.

This is a pretty fundamental part of OSGi components. All the services you can see in the webconsole are java objects that have been registered with some metadata and a type.

A Navajo function?
Look under 'services' in the OSGi console:

```
[com.dexels.navajo.expression.api.FunctionDefinition]
        description IsArrayMessage( Message )
        functionName IsArrayMessage
        input string
        output	boolean
        service.bundleid 59
        service.scope singleton
        type function
```

It is an object, implementing the com.dexels.navajo.expression.api.FunctionDefinition interface, registered with with functionName IsArrayMessage and type function (I think the rest is optional)
If you want to supply a custom function, that is what you need to do.

Adapters are similar. Resources too. Also more 'internal' parts. The shared store (where workflows can store their persistent state) is a service like anything else:

```
[com.dexels.navajo.sharedstore.SharedStoreInterface]
    component.id 105
    component.name navajo.sharedstore.mongo
    MongoClient.target (name=sharedstore)
    persisted true
    service.bundleid 68
    Service PID navajo.sharedstore.mongo
    service.scope bundle
    Using Bundles com.dexels.navajo.enterprise (57)
```

Pretty much the same story. You want to store it in another way (this one uses mongodb)? Disable this service and supply another.

## Authentication

At this point we don't really have a standard solution for authentication, most of our clients seem to request very specific solutions.
What we do support right now is:

### No authentication
No authentication (any username and password will work). Enable by supplying a (empty) com.dexels.navao.authentication.api.cfg file inside the config folder

### Simple static
Very simple file-based username password 
Enable by supplying a navajo.users.simple.cfg file inside the config folder
The contents should look something like this:
(there is an example file in navajo.example (but renamedas .disabled)) 
```ini
user.exampleuser=1,secretpassword
user.otheruser=2,alsosecretpassword
...
```
So this will enable two users:
 - Userid 1, username: exampleuser password: secretpassword
 - Userid 2, username: otheruser password: alsosecretpassword

This is meant for development work, as it is not particularly secure (we have a plain text password), we could hash the password, that would add some security.

## OAuth 2 Server

TODO -> Also, create reference implementation


## Entities

The entities endpoints are intended to provide an easier endpoint to create API's on top of navajo services, using the REST model.
If we want to integrate our service with external parties, REST is often easier to explain than using plain Navajo scripts.

The endpoint has auto generated documentation, and a JavaScript based testing client:

[http://localhost:8181/entityDocumentation/movie](http://localhost:8181/entityDocumentation/movie)

There is a bit more in-depth explanation of entities [here](https://github.com/Dexels/navajo/wiki/Navajo-entities-or-REST-comes-to-Navajo)


## Hazelcast / clustering

In order to be able to server large amounts of traffic, as well as do 'rolling restarts' to restart without downtime, Navajo servers can run as a cluster.

Let's consider the the following scenario:
We have a loadbalancer (like NGINX or HAProxy), which distributes all requests to a set of (let's say 3) navajo servers:

```dot
               -> Navajo
Loadbalancer   -> Navajo
               -> Navajo
```

For most of the functionality Navajo servers do not need to be aware of other cluster members. Every request is self contained.

But there are situations where it is necessary for cluster members to coordinate.

First of all, some actions only should be done by *one* instance. For example, timetriggers (an action that gets fired every certain time period) should only be fired by one instance, regardless of how many cluster members exist.

Secondly, workflows can respond to certain Navajo service calls (so called navajotriggers). As traffic comes in through a loadbalancer, requests end up on random nodes, we need to detect calls on other instances as well.

For these situation we use hazelcast, a high level in-memory data grid. All cluster members join that grid, and are aware of each other, and use that grid to send events for every navajo call to all other members, so workflows residing on another instance can respond.

In order for this to work, the instances need to be able to communicate. The simplest way to do this is using multicast. In that case, all hazelcast instances will just 'shout' over the network broadcasting their ip number and port, and the receiving nodes will connect to that port.

For simple networks that works reasonably well. To enable it, set the HAZELCAST_SIMPLE=true environment variable.

Alternatively we have a Kubernetes powered discovery mechanism (that will activate automatically when running inside a Kubernetes cluster). That will query the Kubernetes API to locate other pods in the same deployment, and obtain their ip number. Then it can connect as normal.

To troubleshoot hazelcast, there is a 'cluster' endpoint, that will list all cluster members, and who is the 'chief' (= the oldest member that will perform all the centralized services). You can use this overview to see if all the member were able to join the same cluster.
 
[Local Hazelcast metadata](http://localhost:8181/cluster)

## MongoDB

MongoDB is a powerful document database. In a nutshell, MongoDB stores JSON-style documents, and every document can have any 'shape'. MongoDB is especially suited to large amounts of traffic as it can easily scale out to multiple 

This means in the Navajo context that we can easily store TML documents (which are functionally isomorphic to JSON) directly into a mongodb collection, without needing to specify how to exactly insert it. Inversely, any query result from MongoDB can be directly transformed into TML.



## DB Replication / Database triggers

TODO

## Monitoring (MongoDB Required, Kafka optional)

TODO

## PubSub (Kafka) adapters + triggers

TODO

## Status Servlets

For operational purposes, it is important to have some insight into the current state of the system.
The current way to do that is the so called status servlet:

[http://localhost:8181/status](http://localhost:8181/status)

It can be useful for an operator to quickly see of a navajo instance is operational.

We could call it using curl in a terminal:

``` bash
curl http://localhost:8181/status
OK
```

Either the servlet returns HTTP code 200 and the text 'OK' or it will return an error code (I think 500) and a short explanation of what's wrong.

There are quite a few tests that it does. To name a few:

- No unresolved OSGi bundles
- No OSGi components with failed activation
- A successfully constructed Navajo Config
- A successfully constructed Dispatcher
- Thread pools are not full
- ... and some more

Useful as at is for operators, it is even more useful for automation. This allows container runtimes to see if this navajo instance is healthy (and if not it might take some action like restarting the container)

We also use it for load balancers a load balancer (like NGINX) can check multiple backends and spread the traffic between the healthy nodes. If a node gets overloaded, the thread pools will fill up, the status servlet will flip to be unhealthy, the load balancer will notice that and will route the traffic to the other nodes. Perhaps the node recovers after a while, the threads calm down again, the servlet flips to ok again and it will get traffic once more.
