Here is the contribution model for project members who have commit access:

1. Create a new branch for the modular change you will be making. We are moving toward all pull requests that encompass major units to contain the following components by the time they are merged: internal API, code, documentation (which may be just descriptive comments in code), and tests.
2. Make the change(s) in that branch on your local machine.
3. Commit and push changes to the branch.
4. Create a pull request for the proposed changes, as soon as you have some core part of it ready. This allows others to know about the changes you are working on.
5. When you are ready to have the changes reviewed, post a comment to let other committers know that you would like someone to look over the code in your pull request. (NOTE: Comments on pull requests send emails to project members, while pushing commits do not. This is why a comment is important to alert others of your changes, and also to clarify that they are ready for review).
6. Another committer should review your code, make comments, and let you know when all changes have been approved.
7. When the code looks good to both yourself and your approver, **you** will merge the pull request yourself.


For a general description of the development model we are following, see [this git branching model](http://nvie.com/posts/a-successful-git-branching-model/)