## Before you begin

The steps on this page describe how to verify the authenticity of your copy of the Card Conformance Tool (CCT).

For the following procedures, replace any instance of **[PATH\\]** with the file path to your copy of the CCT. Ensure that the file path to your copy of the CCT does not contain any spaces.

When you run any of the commands on this page, the expected SHA256 sum is:

```d0035c281fb36d73e7229e67c472d6d0626f5479092acee6f0100e147000f657```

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

