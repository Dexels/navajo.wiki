# Roadmap for Navajo Development

This document will outline some of the issues and enhancements we are working on, plan to work on, or just thinking about. 
Some are very specific, some are vague and generic.


## Multi lingual scripts
There is no language that is perfect for every task, and the same goes for Navajo scripting. We're used to using Tsl and NavaScript, and adapted it to suit our needs whenever it was necessary. But we should keep exploring other languages to use within Navajo. The structure of Navajo scripts and Java's support for domain specific languages it is feasible to easily plug in different (JVM-based) languages. 
We've done some experiments, JRuby seems an interesting candidate. There is some code supporting it, but it isn't documented yet, and it isn't really pluggable.

## Improve the Navajo Tester
The Navajo Tester has come a long way from its first iteration, and there is still a long way to go. The JSP version isn't too easy to maintain and have some problems integrating with OSGi, so in time we'd like to rewrite it, possibly using Tipi+Vaadin.

Apart from this, the OSGi version of Navajo now also includes the [Apache Felix Webconsole](http://felix.apache.org/site/apache-felix-web-console.html).
This opens up some useful functions 'out of the box':
 - Basic system metrics are visible through that console (or some plugins of the webconsole), so that is a 'free' enhancement we get from the switch to OSGi. On the other hand most (all?) application servers will offer something similar at web application level.
 - Adapters, Functions, Tipi Components etc. are all OSGi services, and can be monitored as such. It's not perfect, as it regards every OSGi service equally (and there can be a *lot*), so it can be tricky to find everything you need.
 - Bundles and components and resources can be added and removed at runtime.
 - Datasources are OSGi configurations, and can be added, removed and edited at runtime.

It opens up some other possibilities:
 - Specialized pages to monitor different components, and we can add the available metadata and documentation.
 - As we move more runtime configuration to OSGi configurations, we can monitor and edit these configurations for free.

I'm unsure if the webconsole model is powerful enough to model the entire Navajo Tester in a Felix webconsole page, so we might need to mix technologies a bit. 

Some other functions we'd like to do from the Navajo Tester (with some obvious overlaps with the developing environment):

 - Edit scripts. For that [Eclipse Orion](http://wiki.eclipse.org/Orion/Project_mission_statement) might be interesting technology
 - View script statistics
 - See script history
 - User management

## Clustering
Clustering is tricky to get right, and right now we need quite some inside knowledge. Currently we use JGroups to spread events between cluster members. We'd like to make that more robust and easy to set up.

Some technologies we're looking into:
 - Hazelcast
 - Apache Karaf Cellar

## Improve scalability
We can scale using clustering to handle many requests, but we are unable to handle request or response documents of arbitrary size. The TML handler doesn't stream the data (binaries are the exception, binaries get streamed to the filesystem, so large binaries shouldn't be a problem) so the maximum size of requests and responses are limited.

Note that it simply isn't good practice to use webservices with extreme amounts of data in a single call. Apart from Navajo memory problems, the risk of connection problems grows too.

Work in progress:
 - Paginating databases. We can paginate large datasets using script inheritance.

## Navajo Development Tools
Most work is done on the XText based editors, local runs are much easier with the OSGi based runtime. We just need to finish the integration. Scheduled for this fall.

Issue Dexels/Navajo#29