Now comes the hard part, atleast understanding it is the hard part, the coding part is fairly simple. 

Git is something even professional developers struggle sometimes with. But it is a very important weapon for your arsenal. Git is a version control system, which simply means it keeps track of our codebase. That's it. Who is coding, which files are being modified, which were deleted or created during our development, and keeping a version copy of every moment when someone commits (saves files for everyone to see) so that you can go back to a previous state if you mess something up in future. 

All the git info aside, right now the main task at hand is to push our local changes in our system to the remote repository. 

> Install git on your system if haven't done already

1. Type in `git status` to check the current status of your working tree. You can check some modified files which are **unstaged**. 
2. Add them to the staged files, by `git add .` which adds all the modified files to the staging area. Unstaged and Staged files means marking what all files we want to **commit** and make a version copy of
3. Now commit the files by adding a small commit message too `git commit -m "added new button component"` 
4. Now the files are ready to be pushed to our remote repository
5. Type in `git push` and that's as simple as that. Check your remote repository on GitHub and you can see the latest commit there. 

> There can be errors while pushing including no upstream, or any other error. You should try figuring those error out by searching the errors online otherwise contact other developers who are used to git. 

Let's create a pull request as the final nail in the coffin and finish our open source contribution