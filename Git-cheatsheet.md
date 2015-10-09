### Check Git

`git --version` (must be > 1.8)

### Config Git

`git config --global user.name "Your real name here"`

`git config --global user.email "your@email"`

Windows: `git init`

`git remote -v`

`git remote add upstream https://github.com/Protonotarios/MyMDb-tools.git`

`git remote -v`

### Clone GitHub repository to your computer

`git clone https://github.com/YOUR-USER-NAME/YOUR-PROJECT.git`

### Synch GitHub :point_right: local repository

`git fetch upstream`

`git checkout master`

`git merge upstream/master`

### Synch local repository :point_right: GitHub

From inside your local dir run:

`git add .`

`git commit -m "summary of your commit here"`

`git push origin master`

### Misc

`git config --list` A report of all configurations