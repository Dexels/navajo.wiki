# Roadmap for Navajo Development

This document will outline some of the issues and enhancements we are working on, plan to work on, or just thinking about. 
Some are very specific, some are vague and generic.


## Multi lingual scripts
There is no language that is perfect for every task, and the same goes for Navajo scripting. We're used to using Tsl and NavaScript, and adapted it to suit our needs whenever it was necessary. But we should keep exploring other languages to use within Navajo. The structure of Navajo scripts and Java's support for domain specific languages it is feasible to easily plug in different (JVM-based) languages. 
We've done some experiments, JRuby seems an interesting candidate. There is some code supporting it, but it isn't documented yet, and it isn't really pluggable.

## Improve the Navajo Tester
The Navajo Tester has come a long way from its first iteration, and there is still a long way to go. The OSGi version of Navajo now also uses the [Apache Felix Webconsole](http://felix.apache.org/site/apache-felix-web-console.html).
This opens up a lot of possibilities:
 - Basic system metrics are visible through that console (or some plugins of the webconsole), so that is a 'free' enhancement we get from the switch to OSGi. On the other hand most (all?) application servers will offer something similar at web application level.
 - Adapters, Functions, Tipi Components etc. are all OSGi services, and can be monitored as such.
 - Bundles and components and resources can be added and removed at runtime.
 - 
