## Before you begin

The steps on this page describe how to verify the authenticity of the downloaded copy of the Card Conformance Tool (CCT). Download the latest release by selecting the *Latest release* .zip file link at [https://github.com/GSA/piv-conformance/releases](https://github.com/GSA/piv-conformance/releases).  Note that the release comment includes the SHA-256 hash of the zip file.  When you run any of the commands described below, the expected SHA256 sum should match the SHA-256 hash in the release comment.

For the following procedures, replace any instance of **[PathToJarFile]** with the file path to your copy of the CCT, omitting the brackets. If the file path to your copy of the CCT contains spaces, you must enclose [PathToJarFile] with quotation marks ("), for instance "C:\Program Files\CCT\".  The distribution .zip file name includes a timestamp of the year, month, day, hour, and minute that the file was built, denoted by **[YYYYMMDDhhmm]**.

**Helpful hint:** Navigate to the folder/directory where the .zip file exists and [PathToJarFile] will be simply FIPS-201-Card-Conformance-Tool-[YYYYMMDDhhmm].

## Verify with Microsoft Command Prompt via Certutil or OpenSSL

* Click **Start**, type **cmd**, and press Enter.

    The **Command Prompt** opens.
* Run one of the following commands:
    * Certutil
    
      ```certutil -hashfile [PathToJarFile]\FIPS-201-Card-Conformance-Tool-[YYYYMMDDhhmm].jar SHA256```
    * OpenSSL

      ```openssl sha256 "[PathToJarFile]"\FIPS-201-Card-Conformance-Tool-[YYYYMMDDhhmm].jar```

## Verify with Microsoft PowerShell

- Click **Start**, type **powershell**, and press Enter.

    **Windows PowerShell** opens.
- Run the following command:
    
    ```Get-FileHash "[PathToJarFile]"\FIPS-201-Card-Conformance-Tool-[YYYYMMDDhhmm].jar | Format-List```

## Verify with Linux/OS X and OpenSSL

- Open a terminal window, and run the following command:

    ```openssl sha256 "[PathToJarFile]"/FIPS-201-Card-Conformance-Tool-[YYYYMMDDhhmm].jar```