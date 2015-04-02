# Contributing to Feel++

If you would like to contribute to Feel++, there are two possibilities for you:
- First, If you are a member of the Feel++ team, you can directly commit changes. If you would like the changes to be reviewed, you can however use the second solution.
- The second solution is to issue a pull-request. A pull-request allows external users (and also users from the team) of the Feel++ repository to push modifications to the repository. The process is described in the following item.

## Issuing a pull request

In this section, we will discuss on how to issue a pull request to merge changes to Feel++.
This guide is an adapted version of the guide provided by Homembrew, it is accessible at this [link](https://github.com/Homebrew/homebrew/blob/master/share/doc/homebrew/How-To-Open-a-Homebrew-Pull-Request-%28and-get-it-merged%29.md).

First let us describe generally how a pull request works. You will start by creating a fork of the Feel++ repository. This will be a copy of the repository on your own github account. You will then create a new branch on this fork and push your changes onto it. Then you will be able to issue a pull-request. 
This will result in a new pull request to appear in the original Feel++ repository. If the pull requests builds correctly (using Travis) and the changes are validated by a Feel++ member, you changes will be merged into the develop branch.

Now for the step-by-step guide for pushing changes:    
* Fork Feel++ repository
  * Make sure you are logged in on Github
  * Go on the Feel++ repository on github.com (https://github.com/feelpp/feelpp)
  * Click on the `Fork` button in the upper right corner of page. It will create a copy of Feel++ on your account.

* Clone your fork and push the changes
  * Clone your fork of Feel++ on your computer. It should be a url similar to: https://github.com/login/feelpp, where login is your github login.
  * Checkout the develop branch of your fork of Feel++: `git checkout develop`
  * Create a new branch based on the develop branch you checked out: 
`git checkout -b bname origin/develop`, where bname is the name of the new branch to be created.
  * Make and commit the modification your want to the repository
  * Push the branch with the modifications to your fork: `git push origin bname`

* Issue the pull request
  * Go on your user page on github and select your Feel++ fork
  * Check that you have the branch you previously pushed in the repository in the branch selector. If not, redo the previous steps
  * If so, switch to it, and click on the green button near the branch selector. You will then be guided through the process of pull request creation.
  * Once the pull request is issued. The modifications won't be merged automatically. You will be able to discuss your proposition through the page of the pull request with Feel++ members. You might be asked to make some additional modifications to your branch. If so, all the following commits to the branch you created will be added to the pull-request until it has been merged into the main repository.