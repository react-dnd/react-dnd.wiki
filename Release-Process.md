Release Process
* Check out the latest version of the source code on `master`
* Clean the project, `yarn install`, and `yarn test`. This should execute cleanly.
* Check out a release branch for the new version being cut (e.g. `git checkout -b v_0_3_12`)
* Publish the package to NPM using `lerna publish`. This will prompt you for the proper semver level to apply. (contact @darthtrevino or an NPM owner to get NPM access for publication)
* Publish the documentation using `yarn run publish-site`
* Push the changes to git. (e.g. `git push && git push --tags`)
* Create a PR to merge the publication to master. If you have administrative privileges, and CI passes, it does not need to pass code review.