# On Your Computer

To create a git repository on your computer navigate to the folder (in the command line) that you want to make into a git repository. You can make an empty folder into a repository or if you have an existing project that you want to start versioning you can do that too.

In the command line type

`$ git init`

Git should now have created a repository structure **.git** folder inside of the current folder. You can start working on versioning your project using the tools we've discussed elsewhere in the tutorial/wiki.

TortoiseGit (and other desktop Git apps) makes it very easy to create a repository in the file explorer. Right click on an empty section within the folder and your context menu will appear. If you look down the list you should see some TortoiseGit options, one of which will be **Git Create Repository Here**.

# Shared Repository

If you want to create a shared remote hosted on the network or internet that doesn't use a service like Github you can create a bare repository. This is a repository with no working tree. It is designed to store a repository as-is with only push/pull actions being used to update it. To create one you can use the following command.

`$ git init --bare`

Additionally you can add the `--shared` flag which allows you to specify who can make changes to the repository. For more information on how init works you can read the git init documentation.

https://git-scm.com/docs/git-init

# On Github

When logged into your Github account you will see an icon at the top right of the screen that represents your account. Just to the left of this is a + icon with a little dropdown symbol. Click the plus and a dropdown will open. Select the first option New Repository. A new page will load and ask you for a name. This should be a short but descriptive name as it will form part of the repository's URL. Spaces in the name will automatically be changed to hyphens. If you prefer using underscores you'll have to add those in manually.

Next you have the option to create a public or private repository. You can change this later but there are some restrictions when making the change. Public repositories can be viewed and cloned by everyone. Private repositories can only be viewed by people with permission to do so. At the time of writing if you are using the free version of Github there are restrictions on the number of people who can work on a private repository.

You then have the option to add a README.md file (.md stands for markdown), a .gitignore file of which there are several programming language-based templates to choose from and finally you can choose a license for your project. All of these options are optional and can be added later manually.

Click the green Create Repository button and Github will generate a new Git project for you, ready to start working on, either in the browser or by cloning it to your computer.

# Forks on Github Repositories

When you create a repository on Github it is linked to your account. Because of this you can't make a fork of the repository. If you are part of one or more organisations you can fork to those. Alternatively if you create a repository and then later create an organisation you can transfer the repository from your personal account to the organisation. You should then be able create a personal fork to help contribute to that repository.

https://help.github.com/en/articles/transferring-a-repository#transferring-a-repository-owned-by-your-personal-account