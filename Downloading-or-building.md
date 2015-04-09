### Navajo 3.0
 - Latest [Navajo Enterprise Non-OSGi Edition (3.0.0)](https://repo.dexels.com/nexus/service/local/repositories/navajo/content/com/dexels/navajo/com.dexels.navajo.enterprise.war/3.0.0/com.dexels.navajo.enterprise.war-3.0.0.war )
 - Latest [Navajo OpenSource Non-OSGi Edition (3.0.0)](https://repo.dexels.com/nexus/service/local/repositories/navajo/content/com/dexels/navajo/com.dexels.navajo.server.deploy/3.0.0/com.dexels.navajo.server.deploy-3.0.0.war)

### Navajo (sportlink edition) (= no slf4j)
 - Latest [Navajo Enterprise Non-OSGi Sportlink Edition (3.0.0)] (https://repo.dexels.com/nexus/service/local/repositories/navajo/content/com/dexels/navajo/com.dexels.navajo.enterprise.war.sportlink/3.0.0/com.dexels.navajo.enterprise.war.sportlink-3.0.0.war )

**Important: Libraries written for Navajo 2.x are not compatible with 3.x, primarily because of package changes. Check the changed packages [here](https://github.com/Dexels/navajo/wiki/Package-changes-in-Navajo-3)**

## Maintenance
- 23/03/2015 2.11.41
- 20/02/2015 2.11.40
- 30/01/2015 2.11.39
- 30/01/2015 2.11.38
- 30/01/2015 2.11.37
- 09/01/2015 2.11.36
- 05/01/2015 2.11.35
- 02/01/2015 2.11.34
- 29/12/2014 2.11.33
- 14/11/2014 2.11.32
- 14/11/2014 2.11.31
- 27/10/2014 2.11.28
- 21/10/2014 2.11.27
 
### Navajo 
- Latest [Navajo Enterprise Non-OSGi Edition (2.11.41)](https://repo.dexels.com/nexus/service/local/repositories/navajo/content/com/dexels/navajo/com.dexels.navajo.enterprise.war/2.11.41/com.dexels.navajo.enterprise.war-2.11.41.war )
- Latest [Navajo OpenSource Non-OSGi Edition (2.11.41)](https://repo.dexels.com/nexus/service/local/repositories/navajo/content/com/dexels/navajo/com.dexels.navajo.server.deploy/2.11.41/com.dexels.navajo.server.deploy-2.11.41.war)

### Navajo (sportlink edition) (= no slf4j)
 - Latest [Navajo Enterprise Non-OSGi Sportlink Edition (2.11.41)] (https://repo.dexels.com/nexus/service/local/repositories/navajo/content/com/dexels/navajo/com.dexels.navajo.enterprise.war.sportlink/2.11.41/com.dexels.navajo.enterprise.war.sportlink-2.11.41.war )

### Release notes:
- 2.11.41
    - Updated REST adapter
    - Updated IcalMap adapter
- 2.11.40
    - Fixed character encoding in XMLMap
- 2.11.39
    - Disabled Mongo Navajostore index initialization
- 2.11.38
    - Added logging when the server ran out of database connections
- 2.11.37
    - Updated ICalMap to use Ical4j
    - Improved logging for threads with multiple connections to same datasource
    - Added logging when running low on available connections to a datasource
- 2.11.36
    - Updated edtftpj.jar (ftp Java-client) to version 2.0.4 supporting specification of port numbers
- 2.11.35
    - Fix in SQLMap when opening multiple connections to same datasource from SingleValueQuery
- 2.11.34
    - Detection of opening multiple database connections to same datasource in same thread
    - Timeout after 60 seconds rather than block forever, when opening a new connection when all available connections are in use.
    - Add random element to the timeout parameter of a connection - prevents massive (re)connection bursts at specific intervals
- 2.11.33
    - Added GetUTF8Length function
- 2.11.32
    - Bugfix in Mongo access store where top-level array messages were not stored properly
    - Added HasIcalEventsbetween function
- 2.11.31
    - Major refactoring of the Mongo Access store
    - Added StringSplitMap
- 2.11.28
    - Removed System.err line that triggered JSON Serialize bug
    - Access objects are uniquely identified by accessId+instance+group instead of just accessId
- 2.11.27
    - Create and store Access object at entry at Dispatcher - update after completing service call
    - Support for  Workflow + piggyback data in MongoStore (NavajoStore)
    - MongoCount function
    - CopyInputMessages support in NavajoMap 
- 2.11.26
    - Navajostore stores groupID 
    - Access objects with in/out doc stored as a whole in seperate collection to allow longer storage
- 2.11.25
    - Bugfixes in navajostore-mongo
- 2.11.24
    - Bugfixes and better support for navajostore-mongo
- 2.11.23
    - Fix for UTF-8 headers in Async Client
- 2.11.22
    - UTF-8 fixes. In some cases, encoding seemed to be dependent on the host system settings. This is incorrect, UTF-8 is the only allowed encoding.
- 2.11.21
    - Minor fix in Navajo Functions (OffsetDate)
- 2.11.20
    - Descriptions of properties can be overridden with a join message map construction
    - Maintenance release
- 2.11.19
    - Fix JSP problem in Tomcat ([Issue 227](https://github.com/Dexels/navajo/issues/227))
- 2.11.17
    - Fixed null pointer exception when using time triggers
    - Removed interrupted stacktrace when shutting down
    - No longer produce a stacktrace when no resolve script is present (OSGi only)
- 2.11.15
    - Fixed character encoding and mimetype of the JSON article output
    - Added support for serverready event (serverevent:serverready). This event is fired upon availability of the workflow engine

- 2.11.13
    -  Performance fix: do not use byte array for request (in servlet) anymore. Do not use file for response anymore (consequence: no more content-length)
    - removed connection.close header in response
    - Fixed problems with shared memory store.

- 2.11.12
    - Fix shutdown errors
    - Remove faulty req/min. window
    - Added parameters/useCluster switch to server.xml

- 2.11.9
    - Improve threading (navajo.api, navajo.core, navajo.queuemanager)
    - ~~Re-use global message creator (navajo.core)~~
    - Reduce log output (navajo.document, navajo.listeners.external)
    - Add function: ReplaceDiacriticCharacters (navajo.function)
    - Fix mail session bug in MailMap (navajo.adapters)
    - Filter diacritic charaters from PAIN adapter (navajo.adapters)

- 2.11.8
    - Fix for infinite (300000 millis) wait in NavajoMap
    - Fast pool size is now 4 x normal pool; priority is now 5 x normal pool; backlog is now 500 instead of 100
    - Added metrics support
    - Parallel workflow revival
    - Using distributed counters (TribalNumber) for triggered web services
    - Correctly clean up listeners for deceased Tribal member
    - TribeMemberDown event is NOT published only by the chief anymore. If chief is only one to act, make sure to implement it correctly in the given method.
- 2.11.7
    - Upgrade slf4j to from 1.6 to 1.7.x
    - Navajo document (Etags support added, digest based compares for binaries)
    - NavajoWrap collection improved to prevent premature cleanup
    - Fixed OSGi classloader issue with NavajoWrap
    - Added (provisional) support for entities
    - Fix encrypt / decrypt
    - Entity support in mongodb
    - Major performance improvements for work flows/listeners
    - Added support for local/global scope for messages (used in navajomap)
    - tribal afterwebservice is now synchronous(!) (just like non-tribal version)
    - Fixed broken single table replication in DBReplication
    - Fixed removal of triggers in case workflow state is left
    - Added support for Tribal Workflow: all work flow instances are persisted in generic folder (not instance specific anymore); now possible to read workflow instance state (can be used from web services)
- 2.11.6
    - Minor fix in SoapListener / Biztalk (Enterprise only)
- 2.11.5
    - Build refactor: No longer is there a sportlink version, there is a sportlink artifact now.
- 2.11.4
    - Update functions
    - Minor fix in SoapListener / Biztalk (Enterprise only)
- 2.11.3
    - Minor fix in SoapListener / Biztalk (Enterprise only)
- 2.11.2
    - Minor fix in SoapListener / Biztalk (Enterprise only)
- 2.11.1
    - Add entity support in TML
    - Add operation support in TML
    - Add 'required' subtype support to TML [(issue 133)](https://github.com/Dexels/navajo/issues/133) (mainly improved API for adding/removing subtypes)
    - Improved MIME detection in Binaries (Support new zip-based office formats)
    - Re-enabled service logging for OSGi (OSGi only)
    - Listeners (Servlet 3) now also support a Gzip-filter (OSGi only)
    - Legacy listeners now also support a Gzip-filter (OSGi only)
    - Legacy listeners now use Declarative Services to register (OSGi only)
    - Sequence call for Postgres was broken for SQLMap
    - SoapMap can deal with empty responses now [(issue 155)](https://github.com/Dexels/navajo/issues/155) 
    - Tenant specific scripts now work properly in OSGi (OSGi only) [(issue 111)](https://github.com/Dexels/navajo/issues/111)
    - New expression literal type for navajo
    - Upgrade SLF4J version to 1.7.5 (Non-sportlink only)
    - Will prevent setting null values to MDC (slf4j) as not all logging backends support that [(issue 121)](https://github.com/Dexels/navajo/issues/121)
    - Enterprise Biztalk listener now uses non-chuncked HTTP
    - SharedStore now supports sequences
    - Memory leak in tasks: Failed service submits remained in memort [(issue 22)](https://github.com/Dexels/enterprise/issues/22)
    - Added MongoGetBinary and MongoStoreBinary functions...
    - Added SharedStore implementation for sequences. Use tribemanager lock instead of sharedstore lock.
    - Added MongoGetSequence function

- 2.10.10
    - Fixed Tribal-awareness for Integrity violations
- 2.10.9
    - Grus (JDBC Connection Broker) now blocks when connections are full and unblocks when connection becomes available
    - Grus connections are now resilient to duplicate free connection calls. Duplicate calls are recognized and ignored.
    - Now using Distributed Reference Count to SharedStore when communication Navajo objects references in the cluster. SharedStore objects are cleaned when reference count is 0.
    - Navajo Database Trigger now uses single threaded thread pool to process DatabaseMutation objects.
    - Fixed issue when updating Navajo Database Trigger in workflow definition
- 2.10.8
    - Fixed HTTPS support in ClientInterface using setHttps(true)
    - Added support for client certificates: using setClientCertificate in ClientInterface
    - Fixed HTTPS support in Asynchronous client
    - Added support for client certificates: using setClientCertificate in AsyncClient
    - Fix NavajoMap problem with remote HTTP resources

- 2.10.7
    - Refactored Grus SQL Connection Broker.
    - Navajo Database Trigger are now based on Tribal Topic. Supporting multiple triggers on the same table using only 1 event on the database side. Also Navajo Database Triggers are now resilient to Navajo instance restarts.
    - Navajo Map to external Navajo servers is now based on Async Jetty HTTP client
    - Added support for publish/subscribe (Topic) in TribeManager. Implemented for Hazelcast TribeManager.
    - Added MongoDB/GridFS implementation for SharedStore Interface.
- 2.10.4 
    - Hazelcast implementation of TribeManager
    - Hazelcast implementation of SharedStoreInterface
    - Removed JGroups implementations
    - XML se-/deserialization of Workflow instances
    - Lucene updated to 3.6
    - Fixed Navajo Asyncstore thread
    - Navajo Mongo supports multiple replica set hosts
    - Dump Navajo request before validations block
   
- 2.10.2 Update adapters (attachment, PAIN)
- 2.9.40
  - Fix build problem in 2.9.39
- 2.9.39
  - Navajo document now supports extra date format (patch for bad iOS code) 
- 2.9.38 
  - MailMap supports attachment disposition. 
  - SQLMap: Legacy mode is now detected properly
  - SQLMap: Streamable result sets
  - NavajoGroupAdapter: New parallel navajo map
 - 2.9.37.1 Hot-fix for enterprise synchronization
 - 2.9.37 (21/1) Re-deployed version with new Navajo functions
 - 2.9.36 Update in MongoDb
 - 2.9.35 Fix problem with signing conflicts jzlib <-> smackx 
 - 2.9.34 Fix in implentation of Round function

### Tipi 
 - Latest [Tipi Vaadin war file (1.0.5)](https://source.dexels.com/nexus/content/repositories/navajo/com/dexels/navajo/com.dexels.navajo.tipi.vaadin.war.deploy/1.0.5/com.dexels.navajo.tipi.vaadin.war.deploy-1.0.5.war)

## Repositories

 - Nexus (up, nearly ready for primetime)
 - OBR (OSGi bundle repository) also hosted by Nexus, nearly ready for primetime. OBR is used mostly by Apache Felix based OSGi runtimes. For a good example, check [Apache Karaf](http://karaf.apache.org/).
 - P2 (Eclipse update site) Nexus still lacks support, but I expect that soon. I do have 'manual' p2 builds, but they are intense to maintain, so unless there is an lot of demand for that, I'll wait for the Feature support of Nexus.

## Continuous integration

 - There is a Jenkins CI server running at [censored until I figure out the permissions settings] ![build status](https://source.dexels.com/jenkins/job/Build_GitHub/badge/icon)

## Cloning source code
Should be as easy as:

git clone git://github.com/Dexels/navajo

(Please check the github help in case of trouble, it's way better than I could ever write it.)

## Participating
1. You can fork your own clone of the navajo repository, of which you'll have total control. If you want us to include your updates in the main navajo repository, send us a pull request and we'll have a look.
2. You can request to be added to the Dexels team, in that case you can participate directly.

## Building
1. Go to the source dir.
2. type 'mvn install'
3. There is no step 3. 