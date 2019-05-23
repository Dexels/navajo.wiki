# Automatic testing in Navajo

Now we have fully automatically building demo application (including data) [[Navajo Example]] I've looked into automatic testing a bit. I landed on a framework called Karate, based on Cucumber.
It uses a pretty intuitive language to make assertions about http api calls.

It looks something like this:

```
	Scenario: Test if the navajo tester is available
		Given url baseUrl+"/tester.html"
		* print "Using url: "+baseUrl+"/tester.html"
		When method get
		Then status 200
```

This is pretty much the simplest test: It checks an http endpoint and checks if it indeed returns code 200. In this case it checks if the navajo tester is up.

I wrote a few of these tests, just to see if the navajo server is doing ok.
A pretty useful one seems to be the one that checks the OSGi system console:

```
	Scenario: Test if the system contains unresolved bundles
		Given url baseUrl+"/system/console/status-Bundles"
		When header Authorization = consoleAuth
		When method get
		Then status 200
		And match response !contains 'installed'
		And match response !contains 'resolved'
```

This one checks the bundle status page of the system console, and asserts that no bundles are in the installed or resolved state. As the base container builds and these tests are all run from CI, any screwups in OSGi dependencies will show up here.

The first thing I wanted to do was to do a sort of sanity check on the server. Do all the endpoints work?
