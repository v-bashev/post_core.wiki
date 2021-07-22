## Import poST core project to the Eclipse IDE from remote repository
1. Download and install [Eclipse](https://eclipse.org/downloads/).
2. From the Eclipse "Help" -> "Eclipse Marketplace..." install / update:\
  2.1. Eclipse Xtext\
  2.2. Eclipse PDE (Plug-in Development Environment)
3. Copy the link to download the repository over the HTTPS protocol:\
   `https://github.com/v-bashev/post_core.git`
4. In an empty Eclipse Workspace open: "File" -> "Import..." -> "Git" -> "Projects from Git" -> "Clone URI" ->\
   Insert the copied link -> "Next" -> Select only `main` branch (Optional: select the directory) -> "Next" and follow the prompts
5. After installing and building the project, open the package: "su.nsk.iae.post/src/su.nsk.iae.post"\
   Right-click on the file "GeneratePoST.mwe2" -> "Run As" -> "MWE2 Workflow"
6. Done

## poST core project directory
Project source code will be stored in separate directory (For windows: `C:\Users\<user>\git\post_to_st`) with `.git`, or in another directory selected in point 4.\
Local Eclipse Workspace will not store poST core project source code, it will contain a link to poST core project directory.\
In Eclipse Package Explorer the project will be displayed as default project.

## Update poST core project from remote repository
1. Open poST core project directory (see [poST core project directory](https://github.com/v-bashev/post_core/wiki/Import-and-Update-poST-core-project-in-the-Eclipse-IDE#post-core-project-directory))
2. Open any GIT client or terminal
3. Check local files (For terminal: `git status`). The core build may change some indexed files\
  3.1 If there are changes in the indexed files that you did not make, restore them (For terminal: `git restore .`)
4. Update local repository (For terminal: `git pull`)
5. After updating the project, open the package: "su.nsk.iae.post/src/su.nsk.iae.post"\
   Right-click on the file "GeneratePoST.mwe2" -> "Run As" -> "MWE2 Workflow"
6. Done