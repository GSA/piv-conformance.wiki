<link rel="stylesheet" type="text/css" media="all" href="css/test.css" />

## Running the Card Conformance Tool

1. Download the latest release of the FIPS 201 Card Conformance Tool file from [GitHub](https://GihHub.com/GSA/piv-conformance/releases), extract it and use your system's File Explorer to navigate to the **fips201-card-conformance-tool-*Release*-*YYYYMMDDhhmm*** folder.
<img src="images/root-directory.png" style="padding-left: 50px;"/>

2. Double-click the **run.bat** or **run.sh** file depending on whether you're running Windows or a Linux/Unix variant.
<img src="images/main-form.png" style="padding-left: 50px;"/>

## Select a validation profile and card reader
1. For PIV cards, click the **PIV** button on the application icon bar.  For PIV-I cards, click the **PIV-I** button.
<img src="images/select-piv.png" style="padding-left: 50px;"/>

2. If using a different validation profile, you may select the database containing the test cases and parameters from the **File** menu.

<img src="images/file-menu.png" style="padding-left: 50px;"/>'

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The directory lists the available validation profiles.

<img src="images/file-selection-dialog.png" style="padding-left: 50px;"/>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The test tree in the left-hand pane is populated with the test cases associated with the selected validation profile.

<img src="images/test-tree.png" style="padding-left: 50px;"/>

4. In the **Card Reader** drop-down list, select a card reader.

<img src="images/select-reader.png" style="padding-left: 50px;"/>

5. Insert the card you want to test in the card reader that you selected in Step 1.

6. Click **Refresh Readers** to ensure the card is properly reset.

<img src="images/atr.png" style="padding-left: 50px;"/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The **Reader Status** box displays some identifying information about the card.
<img src="images/type-pin.png" style="padding-left: 50px;"/>

## Execute tests
1. Click **Verify PIN and Execute Tests**.

<img src="images/run-test-button.png" style="padding-left: 50px;"/>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The CCT begins running the cases specified in the test database. You can follow along with the tests that have passed or failed in the *test tree* in the left pane

<img src="images/test-tree-error.png" style="padding-left: 50px;"/>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Now you can [view your test results](https://github.com/GSA/piv-conformance/wiki/View-test-results).
