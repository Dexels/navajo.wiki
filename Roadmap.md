# Roadmap for Navajo Development

This document will outline some of the issues and enhancements we are working on, plan to work on, or just thinking about. 
Some are very specific, some are vague.

In no particular order: 

## Unify the Navajo and Tipi deployment model
Navajo and Tipi applications aren't identical, but there is a lot of overlap, and we're aiming for as little differences as possible.

## QoS Monitoring
For each web service the several peformance characteristics need to be learned by the Navajo runtime. For example, response time and request rate. If the system detects an large deviation from a web service's average performance characteristics, an alert can be triggered. For a proper monitoring it is mandatory that both the request- and the response events are logged. Both types of events should be 'monitored' by Navajo triggers. A Navajo triggers enables the complete work flow machinery of navajo. 

##(Distributed) Shared Event Queue

A separate shared event queue runtime is important for the stability of the Navajo system. Such a shared event queue runtime can be implememted using e.g. the Hazelcast (http://http://www.hazelcast.com/) distributed shared map runtime. A Shared Event queue enables a loose coupling between web service calls and triggered workflows.

## Navajo Dependency Checker and Navajo Resources
In a Navajo instance, scripts depend on resources, adapters and possibly other scripts. If one of these dependencies fails (or, better still, is about to fail) the Navajo runtime shouldn't try to run that script.
A more structured definition of "resources" for Navajo. A database can be a resource, but also an external web service, a remote FTP site, a mail server, or even another Navajo server. 

A more more formal definition of resources enables the detection of unavailable/misbehaving resources and associatively unavailable Navajo services.

As it is now, a non responsive database connector can bring down an entire server, in the proposed solution it would only affect the dependent Navajo services.

Another application of a dependency checker would be as a development tool: This can show the developer on which scripts a certain change will have impact. The more script re-use, the more need for such a dependency checker in the realm of development.

## Extend authentication options
For navajo we have a basic plain text username/password authentication, and the Sportlink system has a token based authentication mechanism. We should add the token based authentication to the Navajo core.

## Compile navajo expression to Javascript
Compiling the navajo expressions can have a few advantages. The obvious one would be performance, as many excursions from the Javascript compiler or interpreter to the Navajo Expression interpreter.

The more important one for us would be that the compiler completely understands what functions and resources a script needs. This would help our dependency manager. 

Without this, the script interpreter would run into 'surprise' dependencies, for example with a singlevalue query to a datasource.

## Multi lingual scripts
There is no language that is perfect for every task, and the same goes for Navajo scripting. We're used to using Tsl and NavaScript, and adapted it to suit our needs whenever it was necessary, but we should keep exploring other languages to use within Navajo. The structure of Navajo scripts and Java's support for domain specific languages it is feasible to easily plug in different (JVM-based) languages. 
We've done some experiments, JRuby seems an interesting candidate. There is some code supporting it, but it isn't documented yet, and it isn't really pluggable.

We're interested in what languages you'd want to use, and what the interface with the system would look like. If you have ideas or questions comment on this [issue](https://github.com/Dexels/navajo/issues/30)

## Localization
As TML messages contain descriptions, we should have a way to localize them for different languages. We have a DescriptionProvider interface, but a css based implementation might be better.

## Mapping Navajo contexts onto paths
Right now this is done by a file navajo.properties in the home of the current user (or tipi.properties, in the case of tipi).
This is a bit crude, and perhaps unpractical in some situations. We should talk about what would work better.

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

Issue [#29 here](https://github.com/Dexels/navajo/issues/29)

## Improve accessibility of Navajo configuration
The configuration is tricky, and it just requires too much expertise to get right. The 'server.xml' file is straightforward in itself, but it isn't as self-documenting as it should be.

Currently, we're refactoring all the navajo configuration into OSGi/Metatype configuration. This is done for datasources, and the server.xml is next. For a pretty good primer on what OSGi metatype is, I recommend [this blog post](http://blog.osgi.org/2011/03/metatypes.html)

Once we deprecate the non-OSGi version we can really refactor the configuration structure to whatever we want.

## Navajo Script Testing
We have a long-since deprecated testing framework called NavaTest, and it never really shone. We did learn from it, and the most important lesson is that testing needs to be easy and accessible, otherwise very few will have enough discipline to actually do it.

We can use scripts to test other scripts, but NavaScript isn't really all that suited for that.

## Navajo Sanity Checks
Navajo was always designed to be dynamic and thus to receive many changes to the running system. This 
We have come across serious errors that would have been very easy to detect if there was some 'sanity check' that can detect if the system is roughly in working order. For example, a CVS conflict in a script file is very easy to detect (it isn't even valid xml if that happens).

We don't have concrete plans here yet.

## Describing input/output signature of scripts
We can't really describe what the input or output of a script looks like. We can (usually) extract quite a bit from TSL/Navascript (for example for the WSDL generator) but it isn't always enough.

We want to avoid having a heavy specification that would slow down development too much, or has the risk of getting outdated without the developer noticing.

- XSD-like syntax on top of TML based dom?

No concrete plans.

## Navajo Repositories and deployment

Right now, the navajo installation points at a folder on the local file system. We offer no infrastructure and few guidelines how to get it there. While this offers a lot of freedom, it has a few drawbacks:

 - It can be tricky to push changes to multiple installations, for example in a clustered environment.
 - Navajo isn't aware of what changes, it will only notice when it checks the file. This means that when a script is changed (and may contain a simple error that prevents it from running or even compiling) the Navajo instance won't know until it tries to run that script (at that point it will notice the timestamp and recompile).

We're looking at a few possibilities:

#### JCR (Java Content Repository) 
JCR is a generic API to access tree shaped data, like a filesystem. It should be like JDBC for a filesystem. It has some powerful features over using a regular filesystem, for example:
 - versioning (multiple versions of a node can coexist)
 - locking (simultaneous access can be prevented)
 - observation (a client can 'listen' to changes in a repository)

Drawbacks:
 - It is not widely used, and will introduce a dependency to some implementation, but it is as far as I know the only standard for Java in this area. There are two popular implementations: Apache Jackrabbit (and its spinoff Apache Sling) and Redhat/JBoss Modeshape.
 - An abstraction layer is nice, and allows the back end to be pluggable, but it does carry a risk in the sense that it will *definitely* complicate the architecture, and *maybe* pay itself back in terms of pluggability.

#### Integrate with existing SCM systems
An alternative approach would be to integrate with a version management system, such as Git or SVN. That might give the same advantages, but we'll have to choose wisely.

Finally, if you deploy your applications as a single unit with infrequent changes, all this might be totally irrelevant.

## Task driven applications

(see article published on http://www.sportlinkservices.com/images/stories/articles/tdsoa.pdf)

## Entity model (RDF)

A semantic layer on top of existing web services could offer a huge opportunity for data-mining. An RDF annotation could be used inside web service responses. For each message and property such an RDF annotation can be added. Among other things it enables a normalization procedure for property names, i.e. different names for the same entity do not have to be a problem anymore using RDF meta-data.