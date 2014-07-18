## **Get Installed:** 

`window.installedapps.getIcons({success:iconsGenerated});`

Success returns true when complete.  Application icons are saved to the applications data folder under their package name.    

`file:///data/data/com.awaa.domlauncher/icons/imageFileName.png`

`file:///data/data/com.awaa.domlauncher/icons/com.android.calendar.png`


---

## **Get Installed:**

`window.installedapps.getApps({success:processApps});`

.getApps returns an array that needs to be parsed.

`var appListArray = JSON.parse(returnVal.returnVal);`

Each object in the array has up to four keys:  **name, package, activity, path**.

Sample-

**Name**:  Calendar

**Package**:  com.android.calendar

**Activity**:  .Calendar  - Note - Not all applications have an 'activity'.  Value will be undefined.

**Path**:  Full icon path as shown above.



