The instructions on this page describe how to open and run the Card Conformance Tool (CCT).

## Before you begin

If your card certificates assert different policy object identifiers (OIDs) than the ones the CCT tests, click **Edit** > **Override test OIDs**.

## Open the CCT

1. In your file explorer, navigate to the folder that contains the CCT files.
2. Double-click the **FIPS-201-Card-Conformance-Tool.jar** file.

    The **FIPS 201 Card Conformance Tool** opens.

## Select a card reader and test database

1. In the **Card Reader** drop-down list, select a card reader.
2. In the **Application PIN** box, type the PIN for the card you want to test.
3. In the top navigation bar, click the **PIV** or **PIV-I** button, depending on the type of card you want to test.

## Insert card

1. Insert the card you want to test in the card reader that you selected in step 1 of the **Select a card reader** section.
2. Click **Refresh Readers**.

    The **Reader Status** box displays some identifying information about the card.

## Execute test

1. Click **Verify PIN and Execute Tests**.

    The CCT begins running the tests specified by the test database. You can follow along with the tests that have passed or failed in the *test tree* in the left pane.

Now you can [view your test results](https://github.com/GSA/piv-conformance/wiki/View-test-results).