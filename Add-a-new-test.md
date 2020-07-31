Once the new test has been added to the [Google Sheet](https://docs.google.com/spreadsheets/d/18MKanQHpX590RA93yKY9McEwd74aJiuVihm5VZgzeCA), create the json files by using the `Custom Utilities` scripts.

1) Generate the dashboard JSON: `Export Dashboard JSON`
Paste the contents of the popup into a file called `caddisfly-tests-v2-dev.json`
Upload this file to s3 public bucket using the admin account.
akvoflow-dev2 is the only instance that uses this file, most of the other instances use `caddisfly-tests-v2.json`.
You can now create a survey with your new tests and download them to your app.

2) Generate the caddisfly app's JSON: `Export tests JSON`
Replace the contents of the apps `src/main/assets/tests.json` by this one.
Add drawable/images if required.
Add strings to the correct strings file. Strings can be found in the `Instruction Text` sheet tab.

3) Run the Android UI Tests with the screenshot option "on" on a real device.

`buildConfigField "Boolean", "TAKE_SCREENSHOTS", "**true**"` 

`./gradlew connectedMainExtInspectAndroidTest`

If the tests succeed pull the screenshots from the device:

`adb pull sdcard/Akvo\ Caddisfly/screenshots .`