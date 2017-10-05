## Initial setup
### Create a pkg installer that drops the High Sierra app into /Users/Shared. Then we’ll create a postflight script that kicks off the automated installer using the **startosinstall** command. But to make things easier, we’re going to cache this pkg first, and then have users initiate the install from Self Service.
1. Put a copy of **Install macOS High Sierra.app** in **/Users/Shared** folder.
2. Open **Composer**. Drag and drop the **Install macOS High Sierra.app** from the **/Users/Shared** folder into Composer.
3. Ensure that the user and group permissions for the installer are inherited from the parent folder (**Shared**).
4. Rename the installer something appropriate (for our example, we’ll call it **macOS High Sierra Installer 1.0**).
5. Click the triangle next to the package and right click over **Scripts** and choose **Add Shell Script > postinstall**.
6. Click on the **postinstall** script. Copy and paste this code into the script:
```
#!/bin/sh
## postinstall

pathToScript=$0
pathToPackage=$1
targetLocation=$2
targetVolume=$3

/Users/Shared/Install\ macOS\ High\ Sierra.app/Contents/Resources/startosinstall --applicationpath \
/Users/Shared/Install\ macOS\ High\ Sierra.app --agreetolicense&nbsp;—nointeraction;

exit 0        ## Success
exit 1        ## Failure Failure
```
7. Click **File > Save** and then **File > Build PKG** and choose a place to store the file. Using our example, it will be called **macOS High Sierra Installer 1.0.pkg**.
8. When the pkg is finished being built, drag and drop it into your **Casper Admin** window. This might take some time to upload.
9. Give the pkg a **Category**, **Priority**, and name it accordingly.
10. Quit out of **Casper Admin**.