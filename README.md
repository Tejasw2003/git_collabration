# git_collabration
Exploring how to collabrate in a same repository as a team

Git is a Version Control System.(VCS)
It is used for tracking code changes and remembers the history of a project.

#repository:
 it is a special folder, where Git tracks your project files and their history.

 .git is a hidden folder.
 Git uses it to store information about your project commit history.

 NOTE:
 Most Git actions(like staging, commiting, and view history) happen in local repository.
 only push and pull interact with remote servers like GitHub, GitLab or Big Bucket to Upload or to download changes.

 Git Config:
 Configure Git:
 It is important for version control systems, as git Commit uses this information.

 USER NAME, USER EMAIL both are attached to your commits.

 git config --global user.name "NAME"
 git config --global user.email "You@example.com"

 Configuration Levels:

 There are 3 Levels of configuration:
 1. System (All Users) -- git config --system
 2. Global (Current User) -- git config --global
 3. Local (Local) -- git config --local

 Order of Precedence:
 1.local
 2.global
 3.system

 Creating a New repository:
 You have 2 ways to create a repository.

 1. you can create a repository in local system, intialize git in that repository then ink with github.
 2. you can create a github repository and clone that repository in the local system.

 Let's get to Know to to create a repository in local system and initialize git.

 create a new repository:
 
 command:  mkdir project_name

 Naviagte to that repository:
 
 command: cd project_name

 then Intialize git in that repository:
 
 command:  git init

 What is repository?
 A git repository is a folder that tracks for changes, and the repository stores all your project's history and versions.
 Git creates a hidden folder named ".git" inside the your project repository.

 Show hidden floders:

 command:   ls -a

 What is a New file?

 creating a new file in project floder.

 ls command shows the all files in the folder.

 command:  git status

 It checks which files are tracked.
 understand untracked and tracked files.

 Untracked files:  Any project files in porject folder that git is not yet tracking.
 Tracked files:    Git is watching for changes.
 to make a file tracked, you should add the files into staging area.
 
