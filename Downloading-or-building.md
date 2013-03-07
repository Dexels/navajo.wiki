## Downloading binary distributions

### Navajo
 - Latest [Navajo Enterprise Non-OSGi Edition (2.10.4)](https://repo.dexels.com/service/local/repositories/navajo/content/com/dexels/navajo/com.dexels.navajo.enterprise.war/2.10.4/com.dexels.navajo.enterprise.war-2.10.4.war )
 - Latest [Navajo OpenSource Non-OSGi Edition (2.10.4)](https://repo.dexels.com/service/local/repositories/navajo/content/com/dexels/navajo/com.dexels.navajo.server.deploy/2.10.4/com.dexels.navajo.server.deploy-2.10.4.war)

### Navajo (sportlink edition) (= no slf4j)
 - Latest [Navajo Enterprise Non-OSGi Edition (2.10.4_sportlink)] (https://repo.dexels.com/service/local/repositories/navajo/content/com/dexels/navajo/com.dexels.navajo.enterprise.war/2.10.4_sportlink/com.dexels.navajo.enterprise.war-2.10.4_sportlink.war )
 - Latest [Navajo OpenSource Non-OSGi Edition (2.10.4_sportlink)](https://repo.dexels.com/service/local/repositories/navajo/content/com/dexels/navajo/com.dexels.navajo.server.deploy/2.10.4_sportlink/com.dexels.navajo.server.deploy-2.10.4_sportlink.war)

### Release notes:
 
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

### Navajo UNSTABLE (NON- OSGi)

 - Latest [Navajo Enterprise Non-OSGi Edition (2.10.1)](https://source.dexels.com/nexus/service/local/repositories/navajo/content/com/dexels/navajo/com.dexels.navajo.enterprise.war/2.10.1/com.dexels.navajo.enterprise.war-2.10.1.war )
 - Latest [Navajo OpenSource Non-OSGi Edition (2.10.1)](https://source.dexels.com/nexus/service/local/repositories/navajo/content/com/dexels/navajo/com.dexels.navajo.server.deploy/2.10.1/com.dexels.navajo.server.deploy-2.10.1.war)

### Navajo UNSTABLE (sportlink edition) (= no slf4j)
 - Latest [Navajo Enterprise Non-OSGi Edition (2.10.1)](https://source.dexels.com/nexus/service/local/repositories/navajo/content/com/dexels/navajo/com.dexels.navajo.enterprise.war/2.10.1_sportlink/com.dexels.navajo.enterprise.war-2.10.1_sportlink.war )
 - Latest [Navajo OpenSource Non-OSGi Edition (2.10.1)](https://source.dexels.com/nexus/service/local/repositories/navajo/content/com/dexels/navajo/com.dexels.navajo.server.deploy/2.10.1_sportlink/com.dexels.navajo.server.deploy-2.10.1_sportlink.war)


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