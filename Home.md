**git Workflow Summary:**
We will be a following a feature branch git workflow. At stand-up each day, the day's issues will be identified and populated onto GitHub issues. Group members will then pair program all functional elements of the web app. Workflow will follow a path where each pair will check out to an appropriately feature-named branch, merge from there to the "testing" branch, and only once all tests pass will "testing" be merged with "master" for deployment. After each deployment, the issues on GitHub issues will be reevaluated, and they will be closed out, edited, or replaced as necessary. The "master" branch will be kept deployment ready at all times.

**git Workflow (Detailed)**
1. After completing your last merge, review as a group the issues available on GitHub issues for our repo. Select an issue for you and your partner to work.
2. Clone the repo (if it does not already exist on your computer) 
`git clone git@github.com:jjfeore/bigqueryscheduler.git`
3. Checkout into a new branch with a name appropriate for the feature you are working on.
`git checkout -b featurename`
4. After completing any substantial amount of work, the changes should be saved by A-C-Ping to the feature branch.
`git add files-changed
git commit -m "Descriptive commit message"
git push origin featurename`
5. Approximately every 3 hours, the group should reconvene to discuss each pair's progress. If a group has finished work on an issue and completed tests for it, the issue will be review as a group and merge to the "testing" branch. Merges will be handled via the GitHub website, and all merge conflicts will be reviewed as a group.
6. If your group is not complete, continue working on the feature until it is finished and thoroughly tested.
7. Once all issues have been merged to "testing" and testing is completed, the group will meet to approve a push to master.
8. Reconvene and distribute issues again. If no issues remain, add issues from the pool of stretch goals.