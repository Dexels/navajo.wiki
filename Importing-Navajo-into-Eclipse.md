# Participating

As any open source project, we welcome community input. Here's how.

1. If you just want to have a look at the source code, or try some local modifications, you can just go ahead and clone our main repository. You obviously won't have access to push changes to that repository.
2. If you are a github user and you think you _might_ want to push back some changes or improvements, you can fork your own clone of the navajo repository, of which you'll have total control. If you want us to include your updates in the main navajo repository, send us a pull request and we'll have a look at your changes.
3. If you are member of the Dexels team, you should be able to push changes directly. If that fails, it probably has to do with SSH keys. Check the GitHub help, it's good.

# Setting up Eclipse

## Get Eclipse

I recommend using a fresh eclipse edition.
For example the Modeling tools version:

[http://www.eclipse.org/downloads/packages/eclipse-modeling-tools/indigosr2](http://www.eclipse.org/downloads/packages/eclipse-modeling-tools/indigosr2)

You can also try a new Eclipse 4.2 distribution, the release will be the end of June 2012, but in the current version I did have some problems (with the Github Mylyn plugin), so I'd say wait until at least these plugins work. I'll mention it here these problems are fixed.

Unpack and start eclipse, use a new workspace (sharing workspaces between possibly different versions of Eclipse isn't a good idea).

##Add necessary plugins to Eclipse
Go to Help -> Marketplace

We'll need the following plugins:

 - Git (if needed, some Eclipse distributions come with it preinstalled)
 - Github Mylyn connector
 - Install m2e (Maven integration for Eclipse)
 - Restart.

I've had some weird error from m2e. I didn't really go into it, as both Maven and Ecl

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

## Setting up the Mylyn Issue Manager

 - Window -> Show View -> Other -> Mylyn -> Task Repositories

In the Task repositories view:

 - Tasks -> Add Task Repository -> GitHub Issues
 - Add url: http://github.com/Dexels/Navajo
 - Add your GitHub username / password
 - Test Connection, should be ok -> Finish
 - Say test to 'add query'. Add a name, perhaps a filter.

Now if you look in your 'Task List' (I think it's visible by default, otherwise Window -> Show View -> Task List), you'll see your query with any matching issues.

