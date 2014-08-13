DOMLauncher 2.2.0 switched to an internal statusbar plugin.  

`@return - String, 'shown/hidden'<br>
`@return - Check:  Boolean<br>
`window.statusbar.show({success:gotFullscreen});`<br>
`window.statusbar.hide({success:gotFullscreen});`<br>
`window.statusbar.check({success:gotFullscreen});`<br>

As a reminder, Crosswalk does provide API for Fullscreen only that it requires a users interaction before hand.  