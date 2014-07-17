The Volume Controls Cordova Plugin allows a user to get/set the ringer volume/mode along with the media volume level.  

The system Toast window is disabled by default. It can be flagged as enabled to show it when volume values are changed.

## **Volume Values**

### Value Up

Increases audio stream by one.

`@stream - String, 'ringer/media'`

`@toast -  Boolean, true`

`window.volumecontrols.up({stream:arg, toast:arg, success:function(returnVal){}});`

`window.volumecontrols.up({stream:'ringer', toast:true});`


### Value Down

Decreases audio stream by one.

`@stream - String, 'ringer/media'`

`@toast -  Boolean, true`

`window.volumecontrols.down({stream:arg, toast:arg, success:function(returnVal){}});`

`window.volumecontrols.down({stream:'media'});`
