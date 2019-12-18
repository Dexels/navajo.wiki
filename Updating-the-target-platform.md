# A quick note to set up the target platform.

The target platform is built from the dexels-base project. To update the target platform, update the core.cfg / targetplatform.cfg / container.cfg files there, and push it to master.

Check CircleCI:

https://CircleCI.com/gh/Dexels/dexels-base/tree/master

To see if building the target platform works out.
If you insist, you should be able to run the ant / maven build locally for testing purposes, but I really recommend using CircleCI.

Do check circleci, at the time of writing if there is something wrong, CircleCI won't fail clearly, but have a look at the output, it will show exceptions.

If the builds work, go back to the Navajo repository, and navigate to setup/com.dexels.target folder.

Then run the updateversion.sh

This will query CircleCI to find the latest targetplatform, and build a new target file based on the maven.template.

This *.target file will point to the new repository, and this target will work for Maven / Tycho builds straight away.

You can commit and push these files now, and CircleCI will build all the downstream projects, this will give you a good indication if this target platform is correct.

But to use this target platform in Eclipse, you need to activate it first (I have found no way to do that reliably automatically). 

- Open Preference -> Target platform
- If it hasn't been selected, select the new target platform (the build number should match the one from CircleCI)
- Click 'Edit'
- Select the p2 repository built by CircleCI (Again, the build number should match)
- Click 'Edit' again
- The window will show Categories and Features. Check the box at Maven osgi-bundles category, to select everything in that category.
- Check if the number of bundles seems ok (it is 194 now). If the original target platform build failed it will be much less.
- Ok all dialogs.

Eclipse should rebuild now and be generally happy.
If all works out, commit the target file and share it with the team.

