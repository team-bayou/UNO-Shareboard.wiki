The following is a complete step-by-step walkthrough on how to go from creating a new issue, to submitting it to GitHub, to pushing it from dev to QA to production.

---

### Creating the issue/task

We will be using Waffle to keep track of the issues that will need to be worked on and are currently being worked on. Issues can also be thought of as tasks.

To create a new issue:
- Visit Waffle. Make sure you're on the appropriate board ([Here](https://waffle.io/team-bayou/UNO-Shareboard) for back-end tasks, [here](https://waffle.io/team-bayou/UNO-Shareboard-WebApp) for front-end tasks.)
- Click on "Add Issue" at the top of the page.
- Give the issue a succinct title.
- Fill out the description with as much detail as needed to make it clear what the issue is meant to do.
- Assign to the issue only those who are going to contribute to the issue. If you've touched the branch, you should be assigned.
- Give the issue a relevant label. `enhancement` for a new feature, `bug` for a bug fix.
- If the issue is part of a GitHub milestone, assign the milestone to the issue.

Each issue should have one specific goal in mind and should not deviate from that goal. If you realize you have to change something that is unrelated to the task at hand, create a new issue for it.


### Doing the code

After creating the issue on Waffle, you should create a new GitHub branch to use to work on the issue. Each issue should be associated with its own branch.  

When creating a new branch, use the following naming scheme:  
```
<label>/<issue_number>-<branch_name>
```
where `<label>` is the label that the issue has (enhancement/bug), `<issue_number>` is the number of the issue on Waffle, and `<branch_name>` is whatever name you decide to give to the branch.

All work related to the issue should be done on this branch. Keep your commits small and clean (for example, if you have to add three new methods to an object, make each method addition its own commit).

### Creating a PR for your work

Once you've finished the necessary work and are ready to create a PR from the branch you've created, view your branch on GitHub and click "New pull request." Make sure `dev` is selected as the base branch and your branch is the `compare` branch.

When writing out the description for your PR in the "Leave a comment" box **before submitting the PR**, you must add `closes #<issue_number>` on its own line, where `<issue_number>` is the number of the issue on Waffle. This will tell Waffle that the PR you are creating is associated with the issue that you were completing on Waffle, and that this PR will close that issue.

Once you're done filling out the description, submit your PR.  
Before a PR can be merged into the target branch, another developer must approve of the PR and the PR must pass all build tests.

### Reviewing a PR

To review a PR, click "Add your review" at the bottom of the PR's page, next to the "Review required" warning.

Once you're done reviewing the PR, click the "Review changes" drop-down and fill out your feedback on the review.
- If you aren't ready to approve the PR, but would like some feedback, leave the "Comment" radio button selected when submitting. This will **not** approve of the PR.
- If the PR is approved, click the "Approved" radio button before submitting.
- If the PR needs changes before merging, fill out your feedback and/or request, and select the "Request changes" radio button before submitting. This will require those requests to be filled before approving.

After the PR has been approved as the build has passed, merge in the PR and delete the branch.

### Checking on the build

Once the PR is approved to be merged into dev, a build will be triggered via the Snap CI/CD tool which upon completion will deploy the app to the dev server on Heroku. A pipeline of the deploy process can be viewed at https://app.snap-ci.com/team-bayou/UNO-Shareboard/branch/dev . If every step passes successfully, it will deploy to the dev server on Heroku. 

### Deploying the app

Once the previous step is complete, go to https://dashboard.heroku.com/pipelines/48a703b5-76c3-4975-8dd6-1a991c1586a9 to view if the build has been deployed to the dev server. You should see a message on the dev server box that states it has been deployed within a few minutes of your merge. At this point, test your changes on dev via https://uno-shareboard-dev.herokuapp.com/ . Once all changes have been confirmed to work along with one other team member, click the promote to staging button. After this is done, do not deploy any further. Once a week on Wednesdays we will do our deployment to QA and Production as a team.