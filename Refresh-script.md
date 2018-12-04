- create a new directory in Linux and enter it.
- type bash refresh.sh
- you will be prompted that this directory dose not have a git repo.
- it will request a URL of a remote repo.
- then it will clone the remote repo to this directory.
- if you make changes to the remote repo and then run refresh.sh then it will tell you that the local repo dose contain a git repo and it will tell you that it's out of date, and it will ask you if you want to update the local repo. if you say "no" it will quit. If you say yes then it will ask you if you want to pull or fetch.

https://github.com/zjwda2016/ITC-136/blob/master/refresh.sh

Here is the installation script https://github.com/zjwda2016/ITC-136/blob/master/install.sh

Junqiao was the author of this script with help from the team.