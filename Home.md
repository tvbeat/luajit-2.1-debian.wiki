## How To Build a Debian Package from this repo

**Prerequisites**

You might need to install these packages:
```
sudo apt-get install quilt git-buildpackage
```

**General instructions**

 * clone the repo
 * add the LuaJIT upstream repo as remote
 * git-buildpackage

```
git clone https://github.com/tvbeat/luajit-2.1-debian.git
cd luajit-2.1-debian
git remote add --track v2.1 upstream http://luajit.org/git/luajit-2.0.git
git fetch upstream
git-buildpackage --git-upstream-tree=remotes/upstream/v2.1
```
