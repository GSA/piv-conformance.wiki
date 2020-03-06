## Before you begin

The steps on this page describe how to verify the authenticity of your copy of the Card Conformance Tool (CCT). Download the latest release by selecting the *Latest release* .zip file link at [https://github.com/GSA/piv-conformance/releases](https://github.com/GSA/piv-conformance/releases).  Note that the release comment includes the SHA-256 hash of the zip file.  When you run any of the commands described below, the expected SHA256 sum should match the SHA-256 hash in the release comment.

For the following procedures, replace any instance of **[PathToJarFile]** with the file path to your copy of the CCT. Ensure that the file path to your copy of the CCT does not contain any spaces.

## Verify with Microsoft Command Prompt via Certutil or OpenSSL

* Click **Start**, type **cmd**, and press Enter.

    The **Command Prompt** opens.
* Run one of the following commands:
    * Certutil
    
      ```certutil -hashfile [PathToJarFile]\FIPS-201-Card-Conformance-Tool.jar SHA256```
    * OpenSSL

      ```openssl sha256 [PathToJarFile]\FIPS-201-Card-Conformance-Tool.jar```

## Verify with Microsoft PowerShell

- Click **Start**, type **powershell**, and press Enter.

    **Windows PowerShell** opens.
- Run the following command:
    
    ```Get-FileHash [PathToJarFile]\FIPS-201-Card-Conformance-Tool.jar | Format-List```

## Verify with Linux/OS X and OpenSSL

- Open a terminal window, and run the following command:

    ```openssl sha256 [PathToJarFile]/FIPS-201-Card-Conformance-Tool.jar```