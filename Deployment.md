Development is done in feature branches that are then merged into the `main` branch. Once a new release is ready to be pushed:
 1. Create a new branch off of `main` and name it `release/[new version number]` where `[new version number]` is the next logical [semver](https://semver.org/) increment. 
 2. In this branch, update the version in the `package.json` to match the version in the branch name.
 3. Create a PR for this branch into the `release` branch.
 4. Create a second PR for this branch into the `main` branch.
 5. Once the `release` PR is merged, Heroku will automatically build and deploy the `release` branch to production.