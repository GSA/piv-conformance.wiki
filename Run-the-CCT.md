<link rel="stylesheet" type="text/css" media="all" href="css/test.css" />

## Run the wrapper script

Download the latest release of the FIPS 201 Card Conformance Tool file from [GitHub](https://GihHub.com/GSA/piv-conformance/releases), extract it and use your system's File Explorer to navigate to the **fips201-card-conformance-tool-*Release*-*YYYYMMDDhhmm*** folder.

![fips201-card-conformance-tool-**_Release-YYYYMMDDhhmm_**](images/root-directory.png)

Double-click the **run.bat** or **run.sh** file depending on whether you're running Windows or a Linux/Unix variant.

![FIPS 201 Card Conformance Tool](images/main-form.png)

## Select a card reader and test database
For PIV cards, click the **PIV** button on the application icon bar.  For PIV-I cards, click the **PIV-I** button.

![Select PIV profile](images/select-piv.png)

If using a different profile, you may select it from the **File** menu.

![File menu](images/file-menu.png)

![File selection dialog](images/file-selection-dialog.png)"
 ----
The test tree in the left-hand pane is populated with the test cases associated with the PIV validation profile.

![Test tree](images/test-tree.png)

In the **Card Reader** drop-down list, select a card reader.

![Select reader](images/select-reader.png)

Insert the card you want to test in the card reader that you selected in Step 1.

Click **Refresh Readers** to ensure the card is properly reset.

![ATR](images/atr.png)

The **Reader Status** box displays some identifying information about the card.

![Type pin](images/type-pin.png)

## Execute tests
Click **Verify PIN and Execute Tests**.

![Verify PIN and execute tests](images/run-test-button.png)

The CCT begins running the cases specified in the test database. You can follow along with the tests that have passed or failed in the *test tree* in the left pane

![Test tree error](images/test-tree-error.png)

Now you can [view your test results](https://github.com/GSA/piv-conformance/wiki/View-test-results).
