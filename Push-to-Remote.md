Commits are always done to your local repository. To distribute your changes to other copies you must push the changes to one or more remotes. Remember you can't modify the original directory directly so you can only push to repositories where you have permission, such as your fork. Let's push your current work to your fork.

`$ git push origin my_feature_branch`

You can also specify a different remote branch though for this project this won't be needed.

`$ git push origin my_feature_branch:remote_branch_name`

Once a change has been pushed to your fork you can then request they be added to the original project.