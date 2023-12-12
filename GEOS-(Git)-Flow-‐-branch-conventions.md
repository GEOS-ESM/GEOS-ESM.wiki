Most GEOS repositories have a primare "protected" branch called `main`.   A few also have a protected branch called `develop` but we will ignore this complication for now.

When a new feature or bug fix is contemplated, the first step should be to create an issue in the corresponding GitHub repository.  When created, the issue will then have a number `#xxx`.    Development of the feature/fix should then be on a branch using the convention:
`<type>/<userid>/#xxx-<description>`  where <type> is either "feature" or "hotfix" depending on the nature of the change. E.g., `feature/tclune/#1723-add-yaml-option-to-history`

When ready, the branch should be pushed to GitHub and then a pull request (PR) is made from the feature branch to the main branch.   We generally protect `main` from direct pushes.  The gatekeeper for the repository should confirm that all CI tests and necessary code reviews are complete before pressing the merge button.  GitHub itself will generally enforce this if the repo is setup correctly.  Gatekeepers can override in an emergency, but should use this sparingly.


## Repos with a develop branch
For repos that have a `develop` branch,  new features should be be handled just as above, except that the PR should be to the `develop` branch.   Branches for bug fixes should generally be named `hotfix/<userid>/#xxx-<description` and their pull requests should be onto `main`.  Once merged, a new pull request from `main` to `develop` is needed to propagate the fix for future development.  (See [GitFlow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)) for more info.)