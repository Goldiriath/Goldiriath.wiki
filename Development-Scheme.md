Below follows the development scheme for Goldiriath. All developers should adhere to this scheme when contributing to Goldiriath.

* The `master` branch always reflects the source code for the plugin currently on the server. Only the `release` branch may be merged into this branch. When the `release` branch is merged into this branch, you're expected to reflect your changes on the server as well.

* The `release` branch is the most stable branch not in sync with the server. When this branch is ready to be pushed to the server, it is merged into the `master` branch. The source code on the `release` branch is guaranteed to:
  * Work as expected, with no bugs in initial and thorough testing.
  * Meet all requirements of the `staging` branch.

* The `staging` branch is development sync branch. When this branch meets all requirements of the `release` branch, this branch is merged into the `release` branch. _Other branches_ should merge with this branch in order to keep source code up to date. The source code on the `staging` branch is guaranteed to:
  * Work as expected, with minor bugs at most in initial testing, where testing is possible.
  * Meet all requirements of _Other branches_.

* Other branches are development branches. When other branches meet all requirements of the `staging` branch, this branch is merged into the `staging` branch. Other branches are used for the development of new features, bug squashing and other contributions. The source on other branches are guaranteed to:
  * Compile without compile time errors, unless the last commit on the branch is either prefixed with _[Bleeding]_ or _[WIP]_.
  * Show no errors at server start, unless the last commit on the branch is prefixed with _[Bleeding]_.

