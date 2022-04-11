The assignment that needed to be done.

1. To create a github issue you go onto the issues tab in a repository and click on issue. There you add a description of what is the issue about. It could be bugs, features missing or as a way to have a checklist everyone is aware of.

1. To create a private repo you must create a new repository and set it to private. Then to establish a connection with a local repository, you should use a ssh key created on the local machine with the command 'ssh-keygen -t rsa'. This creates a key that can be added onto the github profile through the settings tab. Afterwards, you use a command 'ssh -T git@github.com' to establish a connection. You must use a passcode to ensure best practices.

1. To fork a repository, you must be able to view the repository and click on the fork button to fork it. You can add a description to give more detail as to what is being done. To create a pull request you go onto the pull request tab and click on the create a pull request button. From there, you choose what you want to pull to another branch or repository. From there the owner or someone with permissions will accept the pull request or close it without approval.\

1. To setup an upstream branch you can use the command 'git push -u origin "BRANCH-NAME"'. This command will set that branch to only push and pull from the branch specified.

1. Git fetch is command that will download the current state of files in the corresponding branch. From there a user can compare the files with the 'git diff' command and note any changes from the remote repository and the local one without changing either. With the git pull command, a user will update their local repository or branch with the remote repository's current file. 