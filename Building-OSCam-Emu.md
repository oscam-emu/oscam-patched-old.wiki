1. Get the latest OSCam-Emu sources from GitHub:
    `git clone https://github.com/oscam-emu/oscam-patched.git`  

1. Go to the oscam-patched directory:
    `cd oscam-patched`

1. Checkout to the master branch:
    `git checkout master`

1. Optionally you can put a SoftCam.Key file into the oscam-svn directory to integrate keys into the binary.  
Note: This does not apply for Mac OSX and Android. SoftCam.Key cannot be integrated on these systems at the moment.

1. Run `./config.sh -g` to choose the features you want.

1. Run `make` to compile OSCam with Emu support.
