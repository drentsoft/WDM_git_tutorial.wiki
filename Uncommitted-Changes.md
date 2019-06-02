Occasionally you may need to update your local repository while you have working unstaged changes in it. You could commit the changes and be done with it but this creates extra history and may bloat the project unnecessarily. As an alternative you can stash your changes.

Multiple stashes are stored in the project as a stack. You can apply or delete any stash in the stack.

With a bit of discipline and correct use of branches I don't see that stashing changes should be needed all that often unless you're collaborating on a specific feature branch with someone and they request that you check a change they've made while you have uncommitted changes that would conflict with theirs.

The basic workflow of stashing is to check your repository's status with

`$ git status`

Next use the command

`$ git stash`

to store the changes. Once you're sure you want to reapply them you can use

`$ git stash apply --index`

You may have to do some cleanup following this. There are other things you can do with stashes such as apply from the stack, creating a branch from the stash or deleting the stash from the stack.

For more information on how stashing works check below.

https://git-scm.com/book/en/v1/Git-Tools-Stashing