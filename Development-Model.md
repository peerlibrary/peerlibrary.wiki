PeerLibrary development model roughly follows [this git branching model](http://nvie.com/posts/a-successful-git-branching-model/). Additionally, even for project members with push access to the repository, we are using GitHub pull requests to achieve code review for any code pushed to the repository.

Steps are as follows:

1. Create a new branch for the modular change you will be making. All pull requests that encompass major units should contain the following components by the time they are merged: code, documentation (which may be just descriptive comments in code), and tests. We try to define and use internal (or even external) APIs as much as possible and always have in mind if you can abstract your code into API. Tests and documentation should be done accordingly.
2. Make the change(s) in that branch on your local machine.
3. Commit and push changes to the branch.
4. Create a pull request against a `development` branch for the proposed changes as soon as possible. This allows others to know about the changes you are working on.
5. When you are ready to have the changes reviewed (this can be multiple times during the pull request development), post a comment to let the community know that you would like someone to look over the code in your pull request. (NOTE: Comments on pull requests send e-mails to project members, while pushing commits do not. This is why a comment is important to alert others of your changes, and also to clarify that they are ready for review.)
6. At least one other project member should review your code, make comments and suggestions, which you should address, and let you know when they believes that the pull request is ready for merge. This is an iterative process.
7. After you are satisfied with the pull request as well, you should merge it yourself.