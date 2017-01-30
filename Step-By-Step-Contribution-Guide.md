The following is a complete step-by-step walkthrough on how to go from creating a new issue, to submitting it to GitHub, to pushing it from dev to QA to production.

---

### Creating the Task

We will be using [Waffle](https://waffle.io/team-bayou/UNO-Shareboard) to keep track of the issues that will need to be worked on and are currently being worked on.

To create a new issue:
- Visit [Waffle](https://waffle.io/team-bayou/UNO-Shareboard).
- Click on "Add Issue" at the top of the page.
- Give the issue a succinct title.
- Fill out the description with as much detail as needed to make it clear what the issue is meant to do.
- Assign to the issue only those who are going to contribute to the issue. If you've touched the branch, you should be assigned.
- Give the issue a relevant label.
- If the issue is part of a GitHub milestone, assign the milestone to the issue.

Issues can also be thought of as tasks. Each issue should have one specific goal in mind and should not deviate from that goal. If you realize you have to change something that is unrelated to the task at hand, create a new issue for it.


### Doing the Code

After creating the issue on [Waffle](https://waffle.io/team-bayou/UNO-Shareboard), you should create a new GitHub branch to use to work on the issue. Each issue should be associated with its own branch.  

When creating a new branch, use the following naming scheme:  
```
<label>/#<issue_number>/<branch_name>
```
where `<label>` is the label that the issue has (enhancement/bug), `<issue_number>` is the number of the issue on Waffle, and `<branch_name>` is whatever name you decide to give to the branch.
