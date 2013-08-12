Refactored maven builds:

 - Keeping the writeversion.jsp file in sync with the released version is no longer necessary
 - The whole 'sportlink' branch is no longer necessary.

To build navajo opensource:

 - Update dependencies to use in the common build/superpom/pom.xml file (in com.dexels.navajo.server.deploy)
 - Update version for the regular version (build/regular/pom.xml)
 - Update version for the sportlink version (build/sportlink/pom.xml)
 - build the whole project
##  Enterprise

Similar. 
 - Update dependencies to use in the common superpom/pom.xml file (in com.dexels.navajo.enterprise.war)
 - Update version for the regular version (build/regular/pom.xml)
 - Update version for the sportlink version (build/sportlink/pom.xml)
 - build the whole project
