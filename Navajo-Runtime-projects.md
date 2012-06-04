Rough overview of the runtime projects, all in the subfolder 'runtime':

## com.dexels.navajo.runtime.dependencies

Maven build of all dependencies. I had to include some binaries because maven deps pulled in some more unwanted binaries. I'll need to identify those and suppress them using a 'provided' scope dependency.

## com.dexels.navajo.runtime.feature
Grouping feature for consistencies sake, although an actual Eclipse feature of these binaries makes no sense whatsoever.

## com.dexels.navajo.runtime.osgi
Basic runtime, no J2EE, servlets or anything, should be used for clientside tipi. This is a tycho project creating an OSGi bundle.

## com.dexels.navajo.runtime.osgi.j2ee
Advanced integration with a servlet engine, the OSGi runtime will start and stop with the servlet context

## com.dexels.navajo.runtime.war
Glues all the above together in one deployable war file
