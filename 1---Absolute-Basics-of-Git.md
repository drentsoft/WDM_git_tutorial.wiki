# What is Git?
Git is a version control system. Unlike a system like SVN which has a centralised repository, Git is a distributed/decentralised version control system. This means that every person who works on a Git project has their own personal copy of the project. This, in theory, makes it much harder to ruin everything (though not impossible). Usually the worst you can do is break your own repository and lose your own work. This can be fixed by cloning the original project or someone else's copy and redoing your work.

# How Git works
Git works by comparing the text content between two versions of a file, line by line and storing the differences or _diffs_. This usually results in saving a lot of space. For example if you have a 100,000 word, 10,000 paragraph text document and you change the contents of the first paragraph Git will store the diff as the removal of the original characters and the addition of the new characters. This may only be a few thousand characters (plus a little data to store location and whether the characters are an addition or removal) or a few kilobytes of information as opposed to the full document which may be several megabytes in size.

Any folder on your computer can be turned into a self contained Git project. When a folder is made into Git project a special folder called .git is created inside that folder. This contains all of the history and data relating to the project.

Git only cares about files and doesn't store empty directories in the project. As such if you want to create an empty project with a specific folder structure you will need to create a trackable file to at least the lowest child in the folder structure and track it.

MyProject/scad/object1/.deleteme

## Tracked vs Untracked Files
By default when you create a file in your project it is untracked. That is, Git is unaware of this file. Any changes to this file will not be stored and no other copy of the repository will have access to the file. You can add a file from the command line using
`git add [path_to_file(s)/folder]`
There are also GUI based Git programs such as TortoiseGit and Github for Desktop which can help with Git functionality and will suggest untracked/unversioned files to add to the project.

You can remove an accidentally tracked file but it's beyond the scope of this lesson.

## Text vs Binary Files
As I mentioned above Git stores the difference in text. As a result binary files, such as those created by Blender cannot be versioned properly. As such when you modify one of these files and commit the changes Git will store a separate copy of the entire file. Some files you might think would be text based cannot be versioned, such as Open Document formats like .odt and .ods files. These are stored as binary with XML data inside. There are tools to convert your non-text text documents but these are beyond the scope of this lesson.

https://medium.com/@mbrehin/git-advanced-diff-odt-pdf-doc-xls-ppt-25afbf4f1105 provides a good overview of the workarounds.