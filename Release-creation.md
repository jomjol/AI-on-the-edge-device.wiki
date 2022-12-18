## Preparing for release

* Changelog is merged back from master branch to rolling branch (should be the last step of release creation)
* All changes are documented in the changelog in rolling branch


## Release creation steps
1. Merge all into master branch
2. Best to wait for the GitHub action to run successfully 
3. On master branch tag the version like "v11.3.1" and don't forget to push it.
4. Wait for the GitHub-Action of release creation. After all is done:
    * the release should be created
    * the artifacts are downloadable from release 
    * The documented changes were applied to the release
5. Merge master back in rolling
