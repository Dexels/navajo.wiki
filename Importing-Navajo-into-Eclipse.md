## Setting up Eclipse

I recommend using a fresh eclipse edition.
For example the Modeling tools version:

[http://www.eclipse.org/downloads/packages/eclipse-modeling-tools/indigosr2](http://www.eclipse.org/downloads/packages/eclipse-modeling-tools/indigosr2)

Unpack and start eclipse, use a new workspace (sharing workspaces between possibly different versions of Eclipse isn't a good idea).

Go to Help -> Marketplace

Install the following plugins:

 - Git (if needed, some Eclipse distributions come with it preinstalled)
 - Github Mylyn connector

Restart.

## Setting up the Workspace

Importing this repository:

 - File -> Import -> Git (Don't use File -> Import -> GitHub, that doesn't seem to work (?) and won't give you write access)
 - Select URI 
 - If you have write access, use the following url: git@github.com:Dexels/navajo.git
 - Select Master
 - Select a working dir that works for you, don't change the actual directory name (navajo), as some legacy Ant scripts  in Navajo Enterprise (.. for enterprise users, that is) will fail in that case. If you don't use legacy and scripts or Navajo Enterprise it really doesn't matter.
 - Click next, it will download the repo, it's about 600MB
 - Import Existing Projects
 - Finish

Eclipse will import all projects and start to build, but it will fail as the target platform configuration (the set of dependencies Navajo needs to compile and run) hasn't been set.

 - Preferences -> Plugin Development -> Target Platform -> Check 'navajo develop'
 - Ok

After quite a download and a full rebuild, all errors should be gone.

