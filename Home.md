# What is Version Control System (VCS) ? 
- Version control is a system that records changes to file or set of files over time so that you can recall specific versions later.

- Such as Git, Mercurial, Bazaar or Darcs

# GIT Setup 
### Every user
/etc/gitconfig
### Specific to your user 
~/.gitconfig or ~/.config/git/config   (--global)
### Whatever repository you're currently using

# YOUR IDENTITY
- The first thing you should do when you install Git is to set your user name and email address.
- This is important because every Git commit user this information, and it's immutably baked into the commits you start creating : 
    $ git config --global user.name "Sang Le"
    $ git config --global user.email sangle@example.com

# YOUR EDITOR
- After your identity is setup, you can configure the default text editor that will be used when Git needs you to type a message.
- If not configure, Git uses your system's default editor.
- Example : 
    $ git config --global core.editor "'path' -multilnst -nosession"

# CHECKING YOUR SETTINGS
    $ git config --list
- You can also check what Git thinks a specific key's value is by typing : 
    Ex : $ git config user.name 
         $ git config user.email

# GETTING HELPS
    $ git help <verb>
    $ git <verb> --help 
    $ man git-<verb>
  Ex : $ git clone --help

# GETTING A GIT REPOSITORY
## Initializing 
- If you're starting to track an existing project in Git, you need to go the project's directory and type : 
$ git init 
- If you want to start version-controlling existing files, you should probably begin tracking those files and do an initial commit. 
   $ git add namefile.c 
   $ git add LICENSE
   $ git commit -m 'initial project version'
## Cloning
   $ git clone linkgithub 


# RECORDING CHANGES TO THE REPOSITORY 
### Checking the Status of Your files
### Tracking New Files
### Staging Modified Files 
### Short Status 
### 





