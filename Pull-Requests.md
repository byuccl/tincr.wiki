## Submit a Pull Request Using Eclipse ##
Whenever features are added or bugs are fixed, these should be submitted via a pull request. This section outlines how to fix a bug in master using Eclipse.

### Requirements ###
* A GitHub account
* Eclipse installed and configured (follow instructions [here](Development#set-up-eclipse) to set up Eclipse)

### Instructions ###

1. Make sure there is an issue filed for the work you will be doing. In this example, we will be fixing [issue #1](https://github.com/bradselw/tincr/issues/1)
1. Make sure your master branch is in sync with the official repo
1. Create a "topic branch"
  1. Change to the branch that you would like to submit the fix to. In this case, I switched to "master"
  1. Create a new branch from the current branch
    1. Right-click on the root node in Script Explorer
    1. Team -> Switch To -> New Branch...
    [[images/eclipse_new_branch_context_menu.png]]
    1. Give the branch a name and check "Configure upstream for push and pull"
    [[images/eclipse_new_branch_form.png]]
    1. Click "Finish"
1. Make your changes
1. Commit your changes and push to remote
  1. Right-click on the root node in Script Explorer
  1. Team -> Commit...
  [[images/eclipse_commit_context_menu.png]]
  1. Fill out the form: First line should be a short description, the rest should be a longer description
  [[images/eclipse_commit_form.png]]
  1. Click "Commit and Push" to commit your changes to your local branch and push to the remote server
  1. Click "Ok" on the summary page
1. Follow the instructions [here](https://help.github.com/articles/using-pull-requests/) to create a pull request on GitHub