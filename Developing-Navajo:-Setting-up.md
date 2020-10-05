As any open source project, we welcome community input. Here's how.

1. If you just want to have a look at the source code, or try some local modifications, you can just go ahead and clone our main repository. You obviously won't have access to push changes to that repository.
2. If you are a github user and you think you _might_ want to push back some changes or improvements, you can fork your own clone of the navajo repository, of which you'll have total control. If you want us to include your updates in the main navajo repository, send us a pull request and we'll have a look at your changes.
3. If you are member of the Dexels team, you should be able to push changes directly. If that fails, it probably has to do with SSH keys. Check the GitHub help, it's good.

# Java Environment

Currently Navojo runs on JavaSE-11, other versions or editions may work, but are not tested. Get your SDK [here](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html).

# Setting up Eclipse

## Get Eclipse

I recommend using a fresh eclipse edition.  (for instance: [https://www.eclipse.org/downloads/packages/release/2020-09/r/eclipse-ide-enterprise-java-developers](https://www.eclipse.org/downloads/packages/release/2020-09/r/eclipse-ide-enterprise-java-developers))

You can try a new Eclipse distribution, as far as I know, it works fine, use the J2EE package, as we will be needing the PDE extensions for developing OSGi

Unpack and start eclipse, use a new workspace (sharing workspaces between possibly different versions of Eclipse isn't a good idea).

## Add necessary plugins to Eclipse
Go to Help -> Marketplace

We'll need the following plugins:

 - Install m2e (Maven integration for Eclipse)
 - Restart.
 - Optional: Install the m2e-tycho configurator from the m2e catalog which helps map the maven-bundle-plugin lifecycle to the Eclipse build cycle: Preferences->Maven->Discovery->Open Catalog ... and search for tycho. This will prevent some editor errors from the m2e plugin, alternatively you can just ignore those errors

## Setting up the Workspace

Set up SSL, if you have a working id_rsa.pub key setup, you can skip this part. That is usually the case on Linux and Mac installations.

 - Eclipse -> Preferences -> General -> Network Connections -> SSH2
 - Generate RSA Key
 - Save private key (if you want, you can add a passphrase), use the standard location
 - Login to GitHub. Account Settings -> SSH Keys -> Add SSH Keys
 - Paste the public key from eclipse

## Importing this repository:

If you don't have commit access, [fork the navajo repo](http://help.github.com/fork-a-repo/). Then you can make the changes you want on your own fork, and then do a pull request, and I'll merge the changes into our own project.

 - File -> Import -> Git (Don't use File -> Import -> GitHub, that doesn't seem to work (?) and won't give you write access)
 - Select URI 
 - If you have write access, use the following url: git@github.com:Dexels/navajo.git
 - Select Master
 - Select a working dir that works for you, don't change the actual directory name (navajo), as some legacy Ant scripts  in Navajo Enterprise (.. for enterprise users, that is) will fail in that case. If you don't use legacy and scripts or Navajo Enterprise it really doesn't matter.
 - Click next, it will download the repo, it's about 600MB
 - Import Existing Projects
 - It may be wise to add them all to a working set, so if you import multiple git repo's it won't get too confusing.
 - Finish

Eclipse will import all projects and start to build, but it will fail as the target platform configuration (the set of dependencies Navajo needs to compile and run) hasn't been set.

 - Preferences -> Plugin Development -> Target Platform -> Check 'navajo develop'
 - While you're here go to Team -> Git -> History and select follow renames. Otherwise, the history will only show history after the Git migration.
 - Ok

After quite a download and a full rebuild, all errors should be gone.

## Building from command line with Maven

First make sure you have Maven installed
If you run on a Mac, we reccommend using Homebrew:
```bash
brew install maven
```
Otherwise follow instructions [here](https://maven.apache.org/install.html).

Also make sure you use the correct JDK:
```
export JAVA_HOME=<JAVA HOME PATH>
```

Then run
```bash
mvn -B  install -DskipTests=true -Denvironment=release -e
```
which should run without errors.

