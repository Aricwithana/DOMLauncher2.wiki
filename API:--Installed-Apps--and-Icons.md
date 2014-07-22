## **Get Icon:** 

`@package- String, 'com.android.calendar'`<br>
`@return- String, 'file:///data/data/com.awaa.domlauncher/icons/com.android.calendar.png'`<br>
`window.installedapps.getIcon({package:'com.android.calendar', success:iconGenerated});`

---

## **Get Icons:** 

`window.installedapps.getIcons({success:iconsGenerated});`

Success returns app list array described below. Application icons are saved to the applications data folder under their package name.    

`file:///data/data/com.awaa.domlauncher/icons/imageFileName.png`

`file:///data/data/com.awaa.domlauncher/icons/com.android.calendar.png`


---

## **Get Installed:**

`window.installedapps.getApps({success:processApps});`

.getApps returns an array that needs to be parsed.

`var appListArray = JSON.parse(returnVal.returnVal);`

Each object in the array has up to four keys:

**Name**:  Calendar

**Package**:  com.android.calendar

**Activity**:  .Calendar  - Note - Not all applications have an 'activity'.  Value will be undefined.

**Path**:  Full icon path as shown above.



