## **Enable:** 

`@return - String, 'enabled'`<br>
'@callback - String, function name when listener fires.`<br>
`window.cellsignal.enable({callback:'cellularSignal', success:cellEnabled});`

This plugin adds a phoneStateListener returning the current cellular level when the level changes.  When a change occurs the plugin uses 'this.webView.sendJavascript()' to trigger the passed function.  

Notice that the triggered function is passed as a string.  This is because the sendJavascript builds the function call and then is evaluated once inside the webview.


## **Disable:** 

`@return - String, 'disabled'`<br>
`window.cellsignal.disable({success:cellDisabled});`

