Developers who want to contribute to the OSCam-Emu project might find these instructions useful.

### How to clone the OSCam-Emu repository and start coding:

`git clone https://github.com/oscam-emu/oscam-patched.git`  
`git checkout master`

### How to set up your local clone to get new revisions from the OSCam SVN repository:

`git svn init http://www.streamboard.tv/svn/oscam/trunk`  
`git update-ref refs/remotes/git-svn refs/remotes/origin/oscam-svn`

### How to get new updates from the OSCam SVN repository:

`git checkout oscam-svn`  
`git svn rebase`


### How to sync OSCam-Emu with new OSCam SVN revisions

`git checkout master`  
`git merge oscam-svn`
