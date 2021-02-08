# Summary
After you [run the Card Conformance Tool (CCT)](https://github.com/GSA/piv-conformance/wiki/Run-the-CCT), there are two locations where you can view your test results.
## View HTML results in a browser
1. Go to **View**, and then select **Display Test Report**.
    The results appear in a new tab in your default browser.
## View CSV results in a spreadsheet
Each time you run the CCT, the tool generates a new conformance_results.csv file with your test log.
1. In your file explorer, navigate to the folder that contains the CCT files.
2. In the **logs\conformancelog** folder, open the ***identifier*-*datestamp*-conformance_results.csv** file where *identifier* is the CHUID FASC-N or GUID, and *datestamp* is the start and stop timestamps of the test run. The results will open in your computer's default spreadsheet software, like Microsoft Excel.
# Detailed Logs
A hexidecimal dump of the values for each tag in each non-empty container can be found in the **logs\containers** directory. 