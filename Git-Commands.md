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