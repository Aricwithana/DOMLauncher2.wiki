## **Value:**

Sets the screen brightness to a specific value. 

`@value- Int, 1-255`<br>
`@return - Int, 1-255`<br>
`window.brightnesscontrols.value({value:53, success:setBrightValue});`

---

## **Up:**

Increases screen brightness via passed step value.

`@value- Int, 1-255`<br>
`@return - Int, 1-255`<br>
`window.brightnesscontrols.up({step:53, success:upBrightValue});`

---

## **Down:**

Decreases screen brightness via passed step value.

`@value- Int, 1-255`<br>
`@return - Int, 1-255`<br>
`window.brightnesscontrols.down({step:53, success:downBrightValue});`

---

## **Enable:**

Enables screen auto brightness.

`@return - String, 'enabled'`<br>
`window.brightnesscontrols.enable({success:enableAutoBright});`

---

## **Disable:**

Disables screen auto brightness.

`@return - String, 'disabled'`<br>
`window.brightnesscontrols.disable({success:disableAutoBright});`

---

## **Toggle:**

Toggles screen auto brightness.

`@return - String, 'enabled/disabled'`<br>
`window.brightnesscontrols.toggle({success:toggleAutoBright});`

---

## **Check:**

Returns the current brightness value or auto brightness mode.

`@flag- String, 'mode/value'`<br>
`@return mode - String, 'enabled/disabled'`<br>
`@return value - Int, 1-255`<br>

`window.brightnesscontrols.disable({flag:'value', success:checkBrightVal});`
`window.brightnesscontrols.disable({flag:'mode', success:checkBrightMode});`
