## Using a Mac:
 * Install [nodejs](https://nodejs.org/en/download/)
 * Install [VS Code](https://code.visualstudio.com/)
   * You'll need to drag it to applications after extraction
 * Install XCode from app store
 * Set git user.email: `git config --global user.email "<github's e-mail>"`
 * `sudo npm install -g ios-sim`
 * `sudo npm install -g ios-deploy --unsafe-perm=true`
 * `git clone ...` to the desired location.

## Using a Windows machine 
(I haven't found a way to connect a iOS device to the virtual machine though...):
 * Install [Virtual box](https://www.virtualbox.org/wiki/Downloads)
 * Using the manual [here](http://www.wikigain.com/install-macos-sierra-10-12-virtualbox/) to configure it to run
 * Update the OS to latest version
 * Download and install xCode 9.2 (which supports this version) from [here](https://developer.apple.com/download/more/)
 * Double click the xip file, it will extract the xCode app
 * Drag it to applications 
 * Install [nodejs](https://nodejs.org/en/download/)
 * `sudo npm install -g ios-sim`
 * `sudo npm install -g ios-deploy --unsafe-perm=true`