## **Launch an Application:** 

`window.launch.app({package:'com.android.calendar'});`
`window.launch.app({package:'com.android.calendar', activity:'.Calendar'});`

Package arg is the minimum required to launch an app but it is best to pass the generated activity if possible.  There is no success call when launching an app since DOMLauncher will be pushed to the background.  If an error occurs and the app does not load, it will present the standard error message and code.

 
## **Launch a Setting:** 

`window.launch.setting({setting:'airplanemode'});`

Individual system settings can be launched directly to.  Pass the name of the setting to launch.
Available list:

accessability<br />
addaccount<br />
airplanemode<br />
apn<br />
appdetails<br />
appdevelopment<br />
apps<br />
bluetooth<br />
dataroaming<br />
date<br />
deviceinfo<br />
display<br />
inputmethod<br />
inputmethodsubtype<br />
internalstorage<br />
locale<br />
locationsource<br />
manageallapps<br />
manageapps<br />
memorycard<br />
networkoperator<br />
nfcsharing<br />
nfc<br />
privacy<br />
quicklaunch<br />
search<br />
security<br />
sound<br />
sync<br />
userdictionary<br />
wifiip<br />
wifi<br />
wireless<br />
battery

