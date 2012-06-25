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
