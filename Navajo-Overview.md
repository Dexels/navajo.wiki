## Adapters

TODO list adapters

## Functions

TODO list functions

## Globals

Globals can be defined in the application.properties files. There can be multiple files (for different tenants) and the global names can be prefixed by a deployment name. (More on that in the multi tenancy / multi deployment section)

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
