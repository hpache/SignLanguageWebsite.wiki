# Intro

Github/git are awesome tools that help optimize workflow if they are used correctly. There is a difference between GitHub and Git, Git is the program that tracks any changes within files stored locally. It was created by Linus Torvalds (Linux dude), and the whole purpose was to make collaborative work with other programmers as easy as possible (known as version control). Github is a service that hosts Git repositories, these are known as remote repos stored outside of your local machine. So as a recap, Git is local and Github is remote! Git has a lot of tools and commands that we can use, and Github adds on to those with neat features like Projects, Actions, Issues, and so on... This page aims to help you, a Git/Github starter, learn about these tools and the development workflow expected for this project. 

# Pull, Add, Commit, and Push

First, we will start with the most basic commands that every Git user should know! 

## Pull

`git pull` Is a command from the git CLI, and all it does is pull(download) the most recent code from the remote repository. Before you do anything, you should always pull code from the repo! Again **ALWAYS PULL CODE FROM THE REPO BEFORE STARTING ANYTHING**. The reason behind this is because we want to prevent any merge/push conflicts; we are working as a group, and there might be a moment in which more than one person is working on the same file. If person A pushes their code to the repo first and the code works, then we won't have a problem. But if we have person B work on that same code and push to the repo, then person B will get a scary error message talking about a conflict. On top of that scary message, person B's code will be modified containing their code and person A's code, and they will be asked to pick which code they want to add or delete. This is a huge pain, and if done multiple times, the GitHub repo can end up being a mess which can only be fixed by deleting the entire thing. This can all be prevented if you always pull code before you start working on anything, it also helps to pull code before pushing your own code just in case someone was working on the same file.

## Add

`git add` is a command that adds the specified files to the staging area. The way Git works is through a four stage process:

1. You write code on your computer and save it.
2. You stage the code with git, basically like preparing a package to be shipped.
3. You move the code from staging to the commit phase, basically like taking a package to the post office and buying the labels/stamps.
4. You push the code to the remote repo, basically like shipping your package to whoever you are sending it to.

`git add` puts you in the second stage. Here you can pick which files you want to get ready to be pushed to the repo. It helps to make sure that you are adding the files you want to add, since it is really easy to undo things at this stage.

You can use `git add --all` to stage all your files, although this is bad practice. I would personally use this for files that were created by another program and have not yet been staged. 

Alternatively, you can use `git add [file name with extension]` to stage individual files. This also gives you the ability to create different commit messages for each file (more on that later).

## Commit

`git commit` is the command that puts you in the third stage. This stage takes all the modified files that are staged, and makes a commit object with them. This object has information on the person who made the changes and the person who committed the changes, along with a unique identifier. Think of this stage as the point of no return; if you modified your code at this point, the changes will not show up, if you added a file by accident, you better undo its commit before moving forward. 

`git commit` will work on its own, but you will end up getting vim along with a message that tells you to write a commit message. In order to avoid that you should always write `git commit -m "message here"` where your message will be descriptive!

## Push

`git push` is the command that puts you in the final stage. This stage is where your code gets uploaded to the remote repo and everyone gets to see all your work, along with the specific changes that you made. There's really not that much to this command other than the fact that you can't undo a push. Once you do the push, it will be permanent, the only way to go back is through GitHub and a tedious process. 

`git push` on its own works just fine, but I like to do `git push origin`, that way git knows that it will push to the remote repo, and I can specify which branch I want if needed. 