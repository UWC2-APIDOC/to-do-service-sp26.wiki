The To-Do Service documents the changes to the code in the commit comments as much as possible.
This allows contributors to review the commit history and quickly review the commit subject lines in a log to see the changes that have been made to the repository.

## A word about commits

Commit messages consist of a subject line or a commit title, and a more detailed message or body. 
The commit's subject line is usually less than 80 characters and describes how the commit changes the product.
For, example, `Adds new reference counting function` or `Removes docs for X and adds docs for Y`.

More details about the commit, such as: what has changed, why it was changed, or how it was changed, can be included in the commit body.
The commit body starts after the first line (the title) and can be as extensive as is necessary.
Unlike the title, the commit body can include markdown notation, such as links to supporting docs or tickets.

When creating a commit title and message, consider what information would be helpful to your future self should you want to come back to this change a year from now.
Your future self will thank you (next year).

## Why only one commit per pull request

**The pull request automation tests each pull request to allow only one commit per pull request.**

This doesn't mean that you can only use one commit when you develop a new feature in a feature branch.
In fact, you should commit frequently to keep track of changes and make it easy to back out of a change that doesn't work.

However, after you've tested your new feature or feature documentation and it's ready to add to the project, you'll need to squash the new commits in your feature branch down to a single commit before your pull request is ready to add to the project.

In your feature branch, your commit titles and messages only need to make sense to you.
When you squash the new commits in your feature branch, the commit title and message in the resulting commit should be formatted as described in the previous section. Think of your future self.

## The fine print

For this process to work as you develop documentation along with your fellow classmates, you'll need to maintain a linear history in your feature branch by using the **rebase** function to keep your feature branch up-to-date.

If you update your feature branch by adding merge commits, you'll no longer be able to squash your new commits into a single commit for your pull request.