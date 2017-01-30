The following is a complete step-by-step walkthrough on how to go from creating a new issue, to submitting it to GitHub, to pushing it from dev to QA to production.

---

### Creating the issue/task

We will be using Waffle to keep track of the issues that will need to be worked on and are currently being worked on. Issues can also be thought of as tasks.

To create a new issue:
- Visit [Waffle](https://waffle.io/team-bayou/UNO-Shareboard).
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
<label>/#<issue_number>/<branch_name>
```
where `<label>` is the label that the issue has (enhancement/bug), `<issue_number>` is the number of the issue on Waffle, and `<branch_name>` is whatever name you decide to give to the branch.

All work related to the issue should be done on this branch. Keep your commits small and clean (for example, if you have to add three new methods to an object, make each method addition its own commit).

### Creating a PR for your work

Once you've finished the necessary work and are ready to create a PR from the branch you've created, view your branch on GitHub and click "New pull request." Make sure `dev` is selected as the base branch and your branch is the `compare` branch.

When writing out the description for your PR in the "Leave a comment" box **before submitting the PR**, you must add `closes #<issue_number>` on its own line, where `<issue_number>` is the number of the issue on Waffle. This will tell Waffle that the PR you are creating is associated with the issue that you were completing on Waffle, and that this PR will close that issue.

Once you're done filling out the description, submit your PR.  
Before a PR can be merged into the target branch, another developer must approve of the PR and the PR must pass all build tests.

### Reviewing a PR (WIP, need an example PR to review)

To review a PR, click ??? (TBD)

Once you're done reviewing the PR, click the "Review changes" drop-down and fill out your comment on the review.
- If the PR is approved, click the "Approved" radio button before submitting.
- If the PR needs changes before merging, leave the default radio button selected before submitting.

After the PR has been approved as the build has passed, merge in the PR and delete the branch.

### Checking on the build

TBD

### Deploying the app

TBD