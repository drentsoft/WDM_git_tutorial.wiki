# Local Repository

Once the project is forked you'll most likely want to dive in and start making changes. You can download a local copy of your fork, as mentioned above, called a clone.

A clone is a copy of a git repository. If you own a repository or have permission you can use the clone to make changes to the original repository. Otherwise any changes you make will be stored only in your local repository and any remotes that you create/clone from your local repository. As stated in the fork page, this is why we must create a fork in order to make changes to a public repository.

# How to Clone your Fork

Navigate to your desired directory on your computer.

If you are using TortoiseGit it provides a context menu in the file manager, right click and select Git Clone. If you have copied the URL it should pre-populate the remote field.

If you are using command line tools you can run `git clone [repository_url]`.

Git will now create a folder in the current directory and populate it with the data from your fork.

You can clone any public (or private repository you have access to) in the same way.

Cloning a personal project that you intend to make changes to should usually be done over SSH rather than HTTP/HTTPS/Git protocol.

You can find more information why here.

https://gist.github.com/grawity/4392747