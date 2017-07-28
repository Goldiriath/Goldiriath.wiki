Below follows the development scheme for Goldiriath. All developers should adhere to this scheme when contributing to Goldiriath.

* The `devel` branch is development sync branch. When this branch meets all requirements of the `release` branch, this branch is merged into the `release` branch. _Other branches_ should merge with this branch in order to keep source code up to date. The source code on the `staging` branch is guaranteed to:
  * Show no errors at server start.
  * Work as expected, with minor bugs at most in initial testing, where testing is possible.


* Branches in the form `feature-XXX` are feature development branches (where XXX is a feature name, for example `feature-skills`). These branches are used for development of _new features_. The source code on these branches are guaranteed to:
  * Compile without compile time errors, unless the last commit prefixed with _[WIP]_.
  * Show no errors at server start, unless the the last commit is prefixed with _[WIP]_.

* Branches in the form `bug-XXX` are bugfix branches (where XXX is the Github issue number for the bug, for example `bug-9`). These branches are used for bug squashing only. The source code on these branches are guaranteed to:
  * Compile without compile time errors, unless the last commit prefixed with _[WIP]_.
  * Show no errors at server start, unless the the last commit is prefixed with _[WIP]_.
