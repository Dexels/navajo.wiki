The Navajo and Enterprise war files are releases, and because of that only have dependencies to releases. In the Maven world, released versions are immutable, so you should build them only once (at least *deploy*) them once. After you release, you increase the version number to the next snapshot, so you are free again to make new unreleased changes.

So if you changed an artifact, you are confident that the changes you made make sense, you can release it. You could do it manually, but I use the following script for that.

Important to know: I *always* increase the version number: When releasing *and* when moving to the next snapshot. Normally in Maven you can have both a snapshot and a release of a version, but the OSGi versioning is incompatible with that.

So if the version of a certain artifact is now 1.0.3-SNAPSHOT when I release I will release 1.0.4 and immediately after deploying increase to 1.0.5-SNAPSHOT

The following script does that. In this case you'd call it from within a navajo project:

com.dexels.navajo.document$> release.sh 1.0.4 1.0.5

(the -SNAPSHOT for 1.0.5 will automatically be added)

It will do the following things:

 - show the version
 - Set the release version (using Tycho, it will update the pom.xml and the MANIFEST.MF)
 - build and upload the artifact to Nexus (mvn deploy)
 - Commit these changes (BEWARE! It is a bit crude, it will commit **ANY** change in your workspace. It can be done better, but for now, you'll need to have a clean workspace, the only changed files should be the pom.xml and the MANIFEST.MF file)
 - Tag this commit
 - Set to the next snapshot version
 - Commmit again
 - Push the commits and the tags (git doesn't push tags by default)

The source of the script:

    cat META-INF/MANIFEST.MF | grep Bundle-Version
    mvn -Dtycho.mode=maven org.eclipse.tycho:tycho-versions-plugin:set-version -DnewVersion=$1
    mvn deploy
    git commit -m "Release of ${PWD##*/} version " -a
    git tag -a -f "Release_${PWD##*/}-" -m "Component release: ${PWD##*/}-"
    mvn -Dtycho.mode=maven org.eclipse.tycho:tycho-versions-plugin:set-version -DnewVersion=$2-SNAPSHOT
    mvn deploy
    git commit -m "Development stream of ${PWD##*/} version " -a
    git push --tags
    git push