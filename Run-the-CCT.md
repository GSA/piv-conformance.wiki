The instructions on this page describe how to open and run the Card Conformance Tool (CCT).

## Run the wrapper script
1. Download the latest release of the FIPS 201 Card Conformance Tool file from [GitHub](https://GihHub.com/GSA/piv-conformance), extract it and use your system's File Explorer to navigate to the [fips201-card-conformance-tool-**_Release-YYYYMMDDhhmm_**](images/root-directory.png) folder.

 &nbsp;![fips201-card-conformance-tool-**_Release-YYYYMMDDhhmm_**](images/root-directory.png)

2. Double-click the **run.bat** or **run.sh** file depending on whether you're running Windows or a Linux/Unix variant.
3. The [**FIPS 201 Card Conformance Tool**](images/main-form.png)  opens.

 &nbsp;![FIPS 201 Card Conformance Tool](images/main-form.png)

## Select a card reader and test database

1. For PIV cards, click the **PIV** button on the application icon bar.  For PIV-I cards, click the Folder icon and select the database of the PIV-I Card Issuer (PCI).  If a database doesn't exist, contact the GSA FICAM Testing lab at fips201ep at gsa dot gov.

 &nbsp;![Select PIV profile](images/select-piv.png)

 You may also select a test database profile from the File menu.

 ![File menu](images/file-menu.png)
 &nbsp;

 &nbsp;![File selection dialog](images/file-selection-dialog.png)

 The test tree in the left-hand pane is populated with the test cases associated with the PIV validation profile.

  ![Test steps](images/test-tree.png)

2. In the **Card Reader** drop-down list, select a card reader.

 &nbsp;![Select reader](images/select-reader.png)

3. Insert the card you want to test in the card reader that you selected in Step 1.

4. Click **Refresh Readers** to ensure the card is properly reset.

 &nbsp;![ATR](images/atr.png)

The **Reader Status** box displays some identifying information about the card.

 5. In the **Application PIN** box, type the PIN for the card you want to test. Note that the card's application PIN retry counter must be greater than 1 or the tool will refuse to attempt to log into the card.

## Execute tests

1. Click **Verify PIN and Execute Tests**.

    The CCT begins running the cases specified in the test database. You can follow along with the tests that have passed or failed in the *test tree* in the left pane.

 &nbsp;![Test tree error](images/test-tree-error.png)

Now you can [view your test results](https://github.com/GSA/piv-conformance/wiki/View-test-results).
