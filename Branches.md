Git stores history in a tree-like structure. Each commit acts like a node in an ever growing truck and any one commit can be split off from the trunk into a sub-tree or branch.

By default a git repository has a single branch called _master_ (the tree trunk in the above example). Any commit made to master can be split into a new branch. Any other branch can also be split into a new branch. Where the tree analogy breaks down somewhat is that when you're done making changes you can merge a branch back into any other branch. Once merged branches can be deleted. There are multiple ways to merge branches. More on this later.

The general rule of thumb is that _master_ branch should contain a "runnable" but not necessarily stable version of the project. That means for software projects that it should compile and ideally run. Stable versions should be maintained in their own version branch and maintained until the next stable branch is ready to be developed.

# The Feature Branch
When you want to make changes to a project, say you want to create a new feature or fix a bug in an existing feature you should create a new branch in which to store the work you do. This is known as a feature branch. A branch can be called anything but is best called something that describes the improvements you intend to make such as lighter_weight_firmware_branch.

To create a branch you can use the command

`$ git branch my_feature_branch`

This creates the branch but you still need to switch into the branch, known as a checkout.

`$ git checkout my_feature_branch`

You can do both of these operations at once by using the command

`$ git checkout -b my_feature_branch`

For more information on using branches you can refer below.

https://docs.godotengine.org/en/3.1/community/contributing/pr_workflow.html

https://www.atlassian.com/git/tutorials/using-branches