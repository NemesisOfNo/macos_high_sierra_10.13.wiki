# Packaging macOS High Sierra
This article was created using JAMF Pro 9.101.0 on Ubuntu 16.04 LTS.
## Initial setup
Create a pkg installer that drops the High Sierra app into /Users/Shared. Then we’ll create a postflight script that kicks off the automated installer using the **startosinstall** command. But to make things easier, we’re going to cache this pkg first, and then have users initiate the install from Self Service.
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

***
# Scoping
## Initial scoping
First, you need to understand your scope of installs accordingly and build any smart or static groups for this ahead of time. For our example, we’re only going to target machines running macOS 10.12.
1. Within your JAMF Pro server, create a new **Smart Computer Group**.
2. Name it **macOS 10.12 Users**.
3. Criteria
    1. **Show Advanced Criteria > Operating System Version like 10.12**.
4. Click **Save**.
This is our target audience who will get the initial cache of the **macOS High Sierra Installer 1.0.pkg** file.

## Scoping machines with the cached pkg
Let’s create our scope for the machines with macOS High Sierra Installer 1.0.pkg cached.
1. Create a new **Smart Group**.
2. Name it **macOS High Sierra (Cached)**.
3. Criteria
    1. Show **Advanced Criteria > Cached Packages**.
    2. **has macOS High Sierra Installer 1.0.pkg** (or whatever you named your package from earlier but it’s important to name this correctly or the scope will fail).
4. Click **Save**.

***
# Policies
## Initial caching policy
1. Within your **JAMF Pro server**, create a new policy.
2. Name the policy accordingly (for our example we’ll call it macOS High Sierra Installer (Cache)) and perform the following:
    1. **General**
        1. Enable the checkbox.
        2. Recurring checkin checked.
        3. Execution once per computer.
    2. **Packages**
        1. Add the installer pkg you created in the beginning.
        2. Action set to Cache.
    3. **Maintenance**
        1. Update Inventory is checked.
    4. Make sure no other settings are set for this policy.
    5. Scope this policy to your **macOS 10.12 Users** group we created earlier.
    6. Click **Save**.
This policy will now go after every machine in scope and cache the installer pkg into the JAMF Waiting Room.

## Install cache policy
1. Within your JAMF Pro server, create a new policy.
2. Name the policy accordingly (for our example we’ll call it **macOS High Sierra Installer (Install)**) and perform the following:
    1. **General**
        1. Enable the checkbox.
        2. Recurring checkin checked.
        3. Execution once per computer.
    2. **Packages**
        1. Add the installer pkg you created in the beginning.
        2. Action set to **Install Cached**.
    3. **Maintenance**
        1. Update Inventory is checked.
    4. Make sure no other settings are set for this policy.
    5. Scope this policy to your **macOS High Sierra (Cached)** group we created earlier.
    6. Click the **Self Service** tab and perform the following:
        1. Make the policy available in Self Service is checked.
        2. Description put all relevant info needed to your users; especially warn them the entire process can take up to 40 minutes.
        3. Ensure the user views the description is checked.
        4. Upload an icon if you like.
        5. Feature the policy on the main page is checked.
        6. Set your category.
    7. Click **Save**.

***

## Post deployment
Your 10.12 users will cache the installer we created earlier in Composer. When the file gets cached, their machines will run inventory reports which will trigger the smart group for the install policy we just created. From this, you can get clever and create notifications to let users know they can install High Sierra from Self Service. Or you can even send an email out when you’ve confirmed your target base is ready to install the cached installer. It’s up to you.