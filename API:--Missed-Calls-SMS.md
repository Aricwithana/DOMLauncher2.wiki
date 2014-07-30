This plugin uses a Java timer.  I would like to do a listener of some sorts but either it can't be or I just can not figure it out.  When the timer fires and there has been a change in value the plugin uses 'this.webView.sendJavascript()' to trigger the passed function callback.  

Notice that the triggered function is passed as a string.  This is because the sendJavascript builds the function call and then is evaluated once inside the webview.

The timer disables and re-enables automatically when application is paused and resumed.

## **Enable:** 

`@flag - String, 'sms/calls'`<br>
`@callback - Int, function name when timer fires.`<br>
`@return - String, 'enabled'`<br>
`window.missedcomm.enable({flag:'calls', callback:'missedCallsChange', success:mCommSucc});`
`window.missedcomm.enable({flag:'sms', callback:'missedSMSChange', success:mCommSucc});`

---

## **Disable:** 

`@flag - String, 'sms/calls'`<br>
`@callback - Int, function name when timer fires.`<br>
`@return - String, 'enabled'`<br>
`window.missedcomm.calls({flag:'disable', callback:'missedCallsChange', success:mCommSucc});`
`window.missedcomm.sms({flag:'disable', callback:'missedSMSChange',  success:mCommSucc});`

---

## **Check:** 

`@flag - String, 'sms/calls'`<br>
`@callback - Int, function name when timer fires.`<br>
`@return - String, 'checked'`<br>
`window.missedcomm.check({flag:'calls', callback:'missedCallsCheck', success:mCommSucc});`
`window.missedcomm.check({flag:'sms', callback:'missedSMSCheck', success:mCommSucc});`
