## JUnit Tests
I'm not a religious evangelist for unit tests, but especially in low level library code they can be very useful to prevent fixed bugs from re-appearing years later.

If you run into a bug that was not caught by a unit test, take a moment to see if you could make a unit test that will catch it in the future.

In some cases it isn't feasible: If you need to run an actual script it is problematic. If you need external resources like a database it could also be too much effort.

The mongodb integration project (com.dexels.navajo.mongo in enterprise) does quite some unit tests, you can look there for inspiration. In circleci, we start a clean empty mongodb database for each test.

So if you do think it is feasible to make a unit test that exposes this bug (or maybe a more generic case), verify that indeed this test fails. Then fix the bug, and see that the unit test succeeds now.

Now we have 'early warning' when this bug shows up again.
