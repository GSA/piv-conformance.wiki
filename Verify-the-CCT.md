## Before you begin

The steps on this page describe how to verify the authenticity of your copy of the Card Conformance Tool (CCT).

For the following procedures, replace any instance of **[PATH\\]** with the file path to your copy of the CCT. Ensure that the file path to your copy of the CCT does not contain any spaces.

When you run any of the commands on this page, the expected SHA256 sum is:

```8d61a76e51fe54b7822a790362d50aedab08c1b0180b112f10dd6f6d597c4509```

## Verify with Microsoft Command Prompt via Certutil or OpenSSL

* Click **Start**, type **cmd**, and press Enter.

    The **Command Prompt** opens.
* Run one of the following commands:
    * Certutil
    
      ```certutil -hashfile [PATH\]FIPS-201-Card-Conformance-Tool.jar SHA256```
    * OpenSSL

      ```openssl sha256 [PATH\]FIPS-201-Card-Conformance-Tool.jar```

## Verify with Microsoft PowerShell

- Click **Start**, type **powershell**, and press Enter.

    **Windows PowerShell** opens.
- Run the following command:
    
    ```Get-FileHash [PATH\]FIPS-201-Card-Conformance-Tool.jar | Format-List```

