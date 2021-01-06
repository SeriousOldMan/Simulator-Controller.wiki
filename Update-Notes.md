Before we start, a note to *Beginners*. If you install Simulator Controller for the first time, you can skip the information below for the moment. They are only important for users, that already configured theier local installation and will want to keep this configuration information, but also want to integrate all the new features as well.

***

Beginning with Version 2.0 an automatic update procedure is available to bring a local configuaration database up to the new specs. After you installed the new realse package, the system will check, whether an update to the configuration database is necessary for this release (and possibly for releases, you left out) and will greet you with the following dialog:

![](https://github.com/SeriousOldMan/Simulator-Controller/blob/main/Docs/Images/Update%20Alert.JPG)

You have three possibilities here:

  1. If you choose "No", the application will continue and will use the currrent configuration information. Everything should work as expected, but some of the new features introduced by this and previous releases might be passive due to missing configuration information. But: If you start the application next time, the question will reappear to give you a chance to perform the update then.
  2. In the case of "Never", you will skip the automatic update and also all future questions. This can be undone, but requires some low level tweaking. More on that later.
  3. If you choose "Yes", the update procedure tries to incorporate all new configuration elements from the distribution into your local configuration database in the *Simulator Controller\Config* folder in your user *Documents* folder. This process will be described in detail below.
  
## Automated update procedure

