## CircleCI

Every commit we do in (most of) our Java projects will be compiled and tested by CircleCI. Any project you are working on, make sure you log into CircleCI and follow these projects. You will be notified if your change broke something.

So:

- Go to https://circleci.com/dashboard

Allow GitHub access to CircleCI (the authorization is linked to GitHub, by having GitHub access you also have CircleCI access)

- Add Project
- Select Projects you commit to

Now you will get updates on build failure. If you push a change that breaks the build, please investigate and fix soon, otherwise others won't have a working continuous integration system.

