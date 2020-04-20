+++ <details><summary> +++
IntelliJ IDEA
+++ </summary><div> +++

- @formatter:off
- show run config into ide services:

    edit configuration -> templates -> Configurations available in Services -> + -> select needed

+++ </div></details> +++

+++ <details><summary> +++
GIT
+++ </summary><div> +++

- Commit message prefixes
    add: upd: fix: refactor: codestyle: cleanup:

- Sync a fork with the upstream repository

    git remote add upstream https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git	
    git remote -v
    git fetch upstream
    git checkout master
    git merge upstream/master

- Change "origin" of your GIT repository
    git remote rm origin
    git remote add origin git@gitlab.iac.spb.ru:toris/esov/source/esov-sso-test-system.git
    git config master.remote origin
    git config master.merge refs/heads/master

 - New git project
    
    git init
    git config --global user.name "Erick Aytkulov"        <!-- конфигурация гита -->
    git config --global user.email "e.aytkulov@gmail.com" <!-- конфигурация гита -->
    git config --global --get http.proxy		  <!-- информация по прокси настройке -->
    git config --global --unset http.proxy		  <!-- сброс прокси -->
    git config --global http.proxy http://login:password@host:port
    git add .						  <!-- добавить все в репозиторий -->
    git add LICENSE					  <!-- добавить лицензию -->
    git commit -m "initial project version"		  <!-- коммит -->
    git remote add origin https://github.com/ErickAi/[project_name].git
    git remote set-url origin https://github.com/ErickAi/[project_name].git
    git push -u origin master

- Configuration
    git config --global user.name "Erick Aytkulov"
    git config --global user.email e.aytkulov@gmail.com
    git config --list
    git config user.name    <-- значение конкретного ключа -->
    git help [параметр]
    git [параметр] --help
    man git-[параметр]
    git help config

+++ </div></details> +++

+++ <details><summary> +++
MongoDB
+++ </summary><div> +++

- default port 27017
- config file default path

    On Linux /etc/mongod.conf
    On Windows <install directory>/bin/mongod.cfg
    On macOS /usr/local/etc/mongod.conf

+++ </div></details> +++

