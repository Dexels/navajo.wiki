Refactored maven builds:

 - Keeping the writeversion.jsp file in sync with the released version is no longer necessary
 - The whole 'sportlink' branch is no longer necessary.

To build navajo opensource:

    mvn clean install 

To build navajo opensource: (without slf4j):

    mvn clean install -f pom_sportlink.xml
 
Note: You _DO_ need to update the versions in pom.xml and pom_sportlink.xml

The workflow for building enterprise has changed too. Check enterprise