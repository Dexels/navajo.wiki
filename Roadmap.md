# Roadmap for Navajo Development

This document will outline some of the issues and enhancements we are working on, plan to work on, or just thinking about. 
Some are very specific, some are vague.

Prioritized todo's:

## Move Club Instances to Postgres
We want to integrally replicate all club instance data to MongoDB, so we can cheaply merge this
data with the rest of the data.

## Cache GitHub locally
Every time we start a Navajo server we clone the entire sportlink repository from GitHub. Git has a
pretty efficient transport protocol, but it still takes up to 20-30 seconds to clone, so a rolling update
of a 10 member cluster will spend serveral minutes waiting on cloning git repositories.
Because a clone contains the entire history of a repository, the repository only gets bigger
We can host a local instance of the Git repository, that should reduce the cloning

## Manage webhooks locally
Every navajo instance registers a webhook to GitHub, so it will receive all future changes.
However, there is a limit to how many webhooks github accepts (30, I think). We should register
the web hook a central place, and then broadcast the changes to all instances, so this is no longer
an issue.

## Observability: Monitoring and Alerting
Making sure that we can observe all important aspects of a system. This is an ongoing operation,
as most other changes to the infrastructure also impact observability in some way.

## Implement Advanced Rate limiting
We have more and more external interfaces to 3rd parties, and we need to make sure they do not
misbehave. As it is now, we simply assume they won’t do more than a sensible amount of calls,
and we contact them when we detect that they are not. This approach has two drawbacks:
* • The third party might do some tests, conclude that apparently they can call as much as they
* want, and architect their system accordingly (for example omitting caching of data). If they would
* notice limits straight away, it might save everyone time and effort.
* • There might be a lot of ‘abuse’ hidden in the system. We only detect excessive abuse.
* • It is politically hard to actually ban a certain client, this makes discussing potential abuse cases
* time consuming and hard to enforce.
This rate limit should be very flexible in it’s configuration (limit per user, per interface, per tenant)
on different time scales (per day, hour, minute)
Obviously, the performance needs to be very good, as it will impact all requests, and it needs to be
robust as problems in this component can have wide impact.

## Replace Crystal Reports
Crystal reports is a very old and unsupported product. Getting it to run on the Rackspace
environments was challenging, and at some point in time it will be impossible to still run it on
modern hardware and OSes.

## Use a modern analytics database
The ‘classic’ reporting options are basically database queries + PDF rendering, and frankly these
are barely interesting given the huge amount of data we have now.
There have been external projects (‘Full Orbit @ KNVB’) to supply more modern analytics, but they
are no longer in service.
We should have a wider discussion on what kind of analytics our clients really need, and research
what kind of infrastructure this will need. Given that we now have ‘pluggable’ replication system,
our options of database are much wider.

`Crystal reports is een te rigide en complexe methode om te voldoen aan de rapportagebehoefte`
`van de sportbonden. Om aan een flexibelere rapportage-behoefte te voldoen is`
`het verder doorvoeren van gedenormaliseerde databases rondom de kern Oracle database`
`noodzakelijk. Deze gedenormaliseerde databases kunnen zodanig worden opgezet dat ze`
`veel eenvoudiger door functioneel beheerders kunnen worden gebruikt om o.a. eigen`
`rapportage op te zetten. Voordat we dat kunnen doen, moeten we evalueren welke`
`rapportages nog nodig zijn, we vermoeden dat er een groot aantal eigenlijk niet/nauwelijks`
`gebruikt wordt.`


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

## Localization
As TML messages contain descriptions, we should have a way to localize them for different languages. We have a DescriptionProvider interface, but a css based implementation might be better.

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

## Navajo Script Testing
We have a long-since deprecated testing framework called NavaTest, and it never really shone. We did learn from it, and the most important lesson is that testing needs to be easy and accessible, otherwise very few will have enough discipline to actually do it.

We can use scripts to test other scripts, but NavaScript isn't really all that suited for that.


## Task driven applications

(see article published on http://www.sportlinkservices.com/images/stories/articles/tdsoa.pdf)

