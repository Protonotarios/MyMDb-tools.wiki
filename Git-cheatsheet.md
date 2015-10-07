### Check Git

`git --version` (must be > 1.8)

### Config Git

`git config --global user.name "Your real name here"`

`git config --global user.email "your@email"`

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

Open a terminal inside your local directory and type:

`git add .`

`git commit -m "summary of your commit here"`

`git push origin master`