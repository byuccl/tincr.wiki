# Working with Forks #

In GitHub, a [fork](https://help.github.com/articles/github-glossary/#fork) is "a personal copy of another user's repository that lives on your account." The material on this page is adapted from the [GitHub documentation](https://help.github.com/articles/working-with-forks/), for use with Eclipse.

## Configuring a remote for a fork ##

This section will describe how to configure a "remote" for a fork in Eclipse. A remote in this context is a remote repository you want to connect to.  For instructions on how to do this from a Git command line, see the [GitHub documentation](https://help.github.com/articles/working-with-forks/#configuring-a-remote-for-a-fork).

A remote repository is a version of your project that is hosted on the Internet or network somewhere. If you followed the steps to [set up Eclipse with Tincr](Development#set-up-eclipse), you will be interacting with two remote repositories: the official repo hosted at <https://github.com/bradselw/tincr> and your own forked copy. Additionally, there is a local (not remote) repo that you have cloned to your machine.

You will probably want to keep your forked repo in sync with the original so that you can receive updates that have been pushed to that repo. The way to do that using Eclipse is to configure a remote for the official repo:

1. In Eclipse, open the Git Repositories view
  1. Right-click on the root of the local repo
  1. "Team" -> "Show in Repositories View"
1. In the Git Repositories view, create a remote
  1. Expand the `tincr` element
  1. Right-click on "Remotes" -> "Create Remote..."
1. Configure the remote
  1. Remote name: `official`
  1. Select `Configure fetch`
  1. Click "OK"
  1. Click "Change..." next to "URI"
  1. URI: `https://github.com/bradselw/tincr.git`
  1. Leave default values for all other fields (User and Password should be your GitHub credentials)
  1. Click "Finish"
  1. Click "Save and Fetch"

## Merging an upstream repository into your fork ##

This section describes how to merge changes from the official repository into your fork from Eclipse. For instructions on how to do this from a Git command line, see the [GitHub documentation](https://help.github.com/articles/merging-an-upstream-repository-into-your-fork/).

To get the changes from the official repo into your forked repo, you will need to first merge the official repo to your local repo and then push the changes to your forked repo:
[[images/git_merge_upstream_to_fork.png]]

1. Merge the upstream repo with your local repo
  1. In Eclipse, right-click on the root of the local repo (in Eclipse, it is the "project" you created when you installed Tincr)
  1. "Team" -> "Merge..."
  1. Expand "Remote Tracking"
  1. Select the remote and branch (i.e. "official/master")
  1. Leave other options at default values
  1. Click "Merge"
1. Push the changes to your fork
  1. In Eclipse, right-click on the root of the local repo
  1. "Team" -> "Push to Upstream..."