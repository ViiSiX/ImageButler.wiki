## SMC

### Branches
* **master**: _master_ branch is the default branch of this repository. It's should be the source code of the main stable release.
* **R/x.x** (for example: _0.0_): branches for main versions, these branches should be protected and merged at every releases. Tagging should also be done in these branches.
* **R/x.x.x** (for example: _0.0.3_): branches for the sub release versions. Develop branches should be merged into these kind of branches. Sub release branches will be deleted at the end of the sub release.
* **D/x.x.x/{issue_number}*_{suffix}***: every develop branches should be indicated to one issue. Suffix should be added if you want to test with 3rd services (ex: Travis). _Develop branches should only be created at your forked repos._
