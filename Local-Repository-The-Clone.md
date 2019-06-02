# Local Repository

Once the project is forked you'll most likely want to dive in and start making changes. You can download a local copy of your fork, as mentioned above, called a clone.

A clone is a copy of a git repository. If you own a repository or have permission you can use the clone to make changes to the original repository. Otherwise any changes you make will be stored only in your local repository and any remote repositories that you create or clones of your local repository. As stated in the fork page, this is why we must create a fork in order to make changes to a public repository.

# How to Clone your Fork

Navigate to your desired directory on your computer.

If you are using TortoiseGit it provides a context menu in the file manager, right click and select Git Clone. If you have copied the URL it should pre-populate the remote field.

If you are using command line tools you can run `git clone [repository_url]`.

Git will now create a folder in the current directory and populate it with the data from your fork.

# Cloning Final Touches

If you want to be able to make changes to the original repository you must add a remote linking your clone to that repository.

By default a cloned repository has one remote, usually called _origin_. In the case of your current clone, this will be the URL of your forked project. Similarly the fork stored on the Github server will likely be set up to see the original repository as its remote.

The standard name for a remote pointing to a repository that origin is based on is _upstream_. As such we will create a remote called upstream. with the command prompt/console still open in your clone directory type the following command.

`$ git remote add upstream [original_repo_url]`

With this done you should now be able to pull changes from original project and update your fork. More on this later.

# Cloning Other Projects

You can clone any public (or private repository you have access to) in the same way.

Cloning a personal project (not hosted on a Git service like Github) that you intend to make changes to should usually be done over SSH rather than HTTP/HTTPS/Git protocol.

You can find more information why here.

https://gist.github.com/grawity/4392747