_Note: this page is WiP._

## Steps

* Determine you have _access_ to the Maven _repository_ (_i.e._, the correct settings file `.m2/settings.xml`).
* Determine the _name_ and _location_ of the bundle to release.
* Determine the bundle _version_ currently _in use_ in production.
* Determine the highest _version_ in the Maven _repository_ (_i.e._, Nexus).
* Determine the _version_ in the _bundle info_ and _Maven POM_ (_i.e._, MANIFEST.MF and pom.xml).
* Check the consistency of these version numbers.
* Determine if you want to make a test release; if so
  * move the change to the "`test`" branch, and
  * release the bundle from that branch (_i.e._, merge and checkout).
* Check the correctness of the shell's `PATH` variable:
  * Check that shell scripts `release.sh` and `releasefull.sh` can be found by the shell.
  * Note: these scripts do _not_ do _error checking_.
* Change the current working directory of the shell to the root directory of the bundle project.
* Call `releasefull.sh` and follow the prompts of the script.
