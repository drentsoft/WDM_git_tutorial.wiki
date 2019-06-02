# Installing

Check if git is installed by running

`git --version` from the command line. You will receive an error if git isn't installed or the git version if it is installed.

To install Git follow the official Git instructions.

[Installing Git - Git SCM](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

# Configuration

Before using Git for collaboration you will want to set your name and email address in your Git configuration. This allows Git to give you credit for your works.
You can set this using GUI tools like TortoiseGit however it's equally simple to do from the command line.

`$ git config --global user.name "John Doe"`

`$ git config --global user.email johndoe@example.com`

If you run this command without the --global parameter from inside a git project you can set a local configuration for that repository.

Github provides a no-reply email address for you to use with your account. This can help protect your personal information when working on a public repository. More information can be found here:

[Github commit Email address](https://help.github.com/en/articles/about-commit-email-addresses)

![No reply email settings](https://github.com/drentsoft/WDM_git_tutorial/blob/wiki_images/noReplyEmailFull.PNG)

It is worth making your email address more secure by enabling the following settings.

![Email security settings](https://github.com/drentsoft/WDM_git_tutorial/blob/wiki_images/emailSecurity.PNG)