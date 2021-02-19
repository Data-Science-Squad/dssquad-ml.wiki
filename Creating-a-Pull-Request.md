A Pull Request (PR) is a way to merge code from one branch into another through a review process. For example, if you develop code in a feature branch that needs to be merged into the production branch (i.e. main branch), you will need to submit a PR and the repo administrator will review the code prior to acceptance into the main branch. This is the approach we will take to ensure the main branches are production-grade.

Follow these steps to submit a Pull Request:

1. Create a new branch
2. Commit and push files to the new branch
3. Sign in to the GitHub repo and click on the 'Pull requests' tab
4. Click 'New pull request'
5. Configure branch comparison using `base:main` *<-* `compare:your-branch`
6. Click 'Create pull request'
7. Leave a comment describing the PR and click `Create pull request` to finalize
8. If necessary, notify the administrator of the Pull Request to prompt a review