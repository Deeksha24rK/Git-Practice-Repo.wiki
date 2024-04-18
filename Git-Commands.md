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