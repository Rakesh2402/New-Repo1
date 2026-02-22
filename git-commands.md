#	Command	        What It Does
1	git init	Initialize a new Git repository
2	git status	Show working tree status
3	git add <file>	Stage changes for commit
4	git commit -m "msg"	Save staged changes with a message
5	git log	Show commit history
6	git diff	Show unstaged changes
7	git config	Get/set Git configuration
8	git log --oneline	Compact commit history
9	git restore <file>	Discard working directory changes
10	git rm <file>	Remove file from tracking

1. Setup & Configuration
git --version
Check which version of Git is installed.

git --version
# Output: git version 2.43.0
git config --global user.name
Set your name for all repositories on this machine.

git config --global user.name "Raakeesh"
git config --global user.email
Set your email for all repositories.

git config --global user.email "rakeshchidri24@gmail.com"
git config --list
View all current Git configuration settings.

git config --list
# Shows: user.name, user.email, core.editor, etc.
git config --global core.editor
Set your preferred text editor for Git (commit messages, etc.).

git config --global core.editor "vim"
# Or: "code --wait" for VS Code, "nano" for nano
git config --global init.defaultBranch
Set the default branch name for new repositories.

git config --global init.defaultBranch main
💡 Tip: Use --global for settings that apply everywhere. Omit it for repo-specific settings. Use --system for machine-wide settings.

Config Scope Hierarchy
Scope	Flag	File	Priority
System	--system	/etc/gitconfig	Lowest
Global	--global	~/.gitconfig	Medium
Local	--local	.git/config	Highest


2. Repository Creation
git init
Initialize a new Git repository in the current directory.

mkdir my-project
cd my-project
git init
git clone <url>
Clone an existing remote repository to your local machine.

git clon
e https://github.com/user/repo.git
git clone https://github.com/user/repo.git my-folder   # Custom folder name
git clone --depth 1 https://github.com/user/repo.git    # Shallow clone (latest only)
git init creates a new repo. git clone copies an existing one. Both result in a .git/ directory.

3. Basic Workflow (Stage → Commit)
git status
Show the current state of your working directory and staging area.

git status
# Shows:
#   - Untracked files (new files Git doesn't know about)
#   - Modified files (changed but not staged)
#   - Staged files (ready to commit)
git status -s   # Short format
# Output:
# M  modified-file.txt      (staged)
#  M unstaged-file.txt       (modified, not staged)
# ?? new-file.txt            (untracked)
# A  newly-added.txt         (newly staged)
git add <file>
Stage a file (move it to the staging area) for the next commit.

git add README.md                # Stage a specific file
git add file1.txt file2.txt      # Stage multiple files
git add .                        # Stage ALL changes in current dir
git add -A                       # Stage ALL changes (entire repo)
git add *.py                     # Stage all Python files
git add -p                       # Interactive staging (choose hunks)
git commit -m "message"
Save all staged changes as a new commit (a snapshot in history).

git commit -m "Add initial project structure"
git commit -m "Fix login validation bug"

4. Viewing Changes
git diff
Show what changed in your working directory (unstaged changes).

git diff                          # All unstaged changest diff README.md                # Changes in a specific file
git diff --staged
Show what's staged and ready to be committed.

git diff --staged                 # Same as: git diff --cached
git diff HEAD
Show ALL changes (staged + unstaged) compared to the last commit.

git diff HEAD
git diff <commit1> <commit2>
Compare two specific commits.

git diff abc1234 def5678
git diff HEAD~2 HEAD              # Compare 2 commits ago vs now
Diff Comparison Chart
Command	Compares
git diff	Working directory ↔ Staging area
git diff --staged	Staging area ↔ Last commit
git diff HEAD	Working directory ↔ Last commit
git diff A B	Commit A ↔ Commit B

5. History & Logs
git log
Show the full commit history with details.

git log
# Shows: commit hash, author, date, message
git log --oneline
Show compact commit history (one line per commit).

6. Undoing Changes
git restore <file>
Discard changes in working directory (revert to last commit).

git restore README.md                 # Discard unstaged changes
git restore .                         # Discard ALL unstaged changes
git restore --staged <file>
Unstage a file (move it back from staging area to working directory).

git restore --staged README.md        # Unstage a specific file
git restore --staged .                # Unstage everything

git squash
git stash
git stash pop
git merge
hit rebase
git pull orgin main / dev
git pull orgin main /dev

adding somemore changes to see what git diff does


Branching Commands

1 git branch - lists all branch
2 git checkout -b feature 1 - ceates new branch called as feature1
3 git checkout branchname - switches branch to give branchname
4- gitlog -give all logs
5 git log --oneline gives all log in  conolidated form

