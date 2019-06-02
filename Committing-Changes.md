Git stores the differences between versions of files in commits. A commit can contain changes from a single file or any number of files). When you make changes to a file they are stored in a staging area within the repository called _index_. In order for the changes to be made permanent in the project history they must be staged and committed to the repository.

To add one or more files to the next commit use the command

`$ git add [file_name] [file_name]`

The changed files are now staged. Finally you must commit the changes.

`$ git commit -m "optional message"`

If you wish to commit without providing a message you can omit the -m flag but it is strongly recommended you mention what changes you made so people can see at a glance what the commit is about.

The general philosophy in Git projects is to commit early and commit often. Rather than making changes to a lot of files at once and grouping the changes into a single commit. That said if you have a lot of changes to add to a commit you can use the following command

`$ git commit -a -m "optional message"`

This will stage and commit all changes.