For more than a year we have been focusing on using more standards, so we can reuse more 3rd party code.

 - Use OSGi for dependency management and OSGi Declarative Services for Dependency Management
 - Use the Felix Webconsole for manage running Navajo instances
 - Use Apache Database Connection Pool instead of our own pool
 - Use OSGi bundles to replace our own classloaders.

A second objective was to add more flexibility to the Navajo Deployments:
 - Move away from the hard dependency on a Servlet container. 
 - Add more and better extension points.

## Modularize Navajo

In 2011 when working on the development tools of Navajo we realized that we had some problems regarding the modularization of Navajo. We decided to convert the codebase to use OSGi, as that is the most widely used, even though it does have the reputation of being complex.

For a quick introduction to OSGi, check [here](http://www.osgi.org/Technology/WhyOSGi)

 - **Convert classpath dependencies to OSGi** (100% done)
 - **Convert functions and adapters to OSGi services** (100% done)
 - **Use dependency injection for all major components** (75% done)
 - **Convert all bundle dependencies to package dependencies** (50% done)

And some more open ended operations:

 - Reduce complexity by reducing exposed packages

## Improve Navajo introspection

## Simplify Navajo configuration

## JavaScript compiler (Mozilla Rhino)

## All code moved to GitHub

## Public issue manager at Git

## All code builds with Maven + Eclipse Tycho

## JDBC datasources now use Apache DBCP

## All JDBC and MongoDb datasources now use the OSGi-based resource model
