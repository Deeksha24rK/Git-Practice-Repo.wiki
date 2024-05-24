# Check if Git is installed / Check git version

`git --version`

# Configuring Git

## Settings

-Name
-Email
-Default Editor
-Line Endings

1. Set a name that is identifiable for credit when review version history

`git config --global user.name "Username"`  

Note - " " / Double qoutes because there is space in value.

2. Set an email address that will be associated with each history marker

`git config --global user.email "email_address"`

3. Set default editor ( Here setting it to VSC )
 
`git config --global core.editor "code --wait"`

4. Opens default editor to edit all global settings ( .gitconfig )

`git config --global -e`

5. Config end of line

`git config --global core.autocrlf input`


# Git Commands

## Steps to clone repository from Github (Remote) and upload the changes to your repository.

1. Create a Repository in GitHub

Steps - 

Click on profile icon (top right) and select `Your repositories`.

Click on the `New` button , and create a repository. Give it a name, add description if you want.

2. Clone the repository to your local machine using command prompt or terminal

`git clone https://github.com/username/repository_name.git`

3. Create files and add them to the staging area using git add command

`git add .`

 or

`git add <filename>`

4. Commit the changes ( add a comment ) using the commit command

`git commit -m "Add the commit message here"`

5. Push the changes to your remote repository using the push command

`git push origin main`

6. Pull the changes to your remote repository using the pull command

`git pull`

Additionally, `git status` shows the state of the working directory, staging area, and the history information.

# Get started by creating a new file or uploading an existing file to GitHub

1. Create a new Project / files locally

- Make it git repository

`git init`

`git add .`

`git commit -m "first commit"`

The git branch -M command in Git is used to rename the current branch

`git branch -M main`

2. Create an empty repo in github

`git remote add origin [url]`

- Check remote repository connected to this repo

`git remote -v`

Change Remote URL:
Since you cloned the project from another repository, it already has a remote URL pointing to that repository. You need to change it to your repository's URL. You can do this using the following command:

`git remote set-url origin <your_repository_url>`

`git push -u origin main`

Git Branch Commands
Default Branch - Main

Branch & Merge
Isolating work in branches, changing context, and integrating changes.

List your branches. A * will appear next to the currently active branch.
git branch
Create a new branch at the current commit:
git branch [branch-name]
Switch to another branch and check it out into your working directory:
git checkout [branch-name]
Merge the specified branch’s history into the current one.
git merge [branch-name]
Show all commits in the current branch’s history.
git log
Show all commits in the current branch’s history in one line.
git log --oneline
Enter q to exit

Create and checkout to newly created branch.
git checkout -b [new_branch]
Rename a Branch
git branch -m old-branch new-branch
Delete a Branch
git  branch -d [branch-name]
Note - You can not delete branch if you are on the same branch. First switch to some other branch, then try deleting.

Undoing in Git
Undo staged changes , this command unstages the changes.
git reset
Undo commited changes , this command uncommits and unstages the changes.
git reset HEAD`1
Undo from a particular commit , here changes are unstaged.
git reset [commitId]
Undo from a particular commit , here changes are completly removed.
git reset --hard [commitId]
Terms
Repo - Repository

Directory - Folder

Terminal or Command Line - Interface for Text Commands

CLI - Command line interface

cd - change directory

Repository - Project , or the folder / place where your project is kept

Github - Website to host your repositories online

Working Tree -

Branch -

PR - Pull request - Request to have your code to be pulled into another branch.
Git Terms
clone : Bring a repo down from the internet (remote repository like Github) to your local machine.

add : Track your files and changes with Git.

commit : Save your changes into Git.

push : Push your changes to your remote repo on Github (or another website).

pull : Pull changes down from the remote repo to your local machine.

status : Check to see which files are being tracked or need to be commited.

init : Use this command inside of your project to turn it into a Git repository and start using Git with that codebase.