## Before you begin

The steps on this page describe how to verify the authenticity of your copy of the Card Conformance Tool (CCT).

For the following procedures, replace any instance of **[PATH\\]** with the file path to your copy of the CCT. Ensure that the file path to your copy of the CCT does not contain any spaces.

When you run any of the commands on this page, the expected SHA256 sum is:

```10dd4d0e08f4259d2fe2424f889d1a986fb7018456215f984f4314c4e11ed4c6```

## Verify with Microsoft Command Prompt via Certutil or OpenSSL

* Click **Start**, type **cmd**, and press Enter.

    The **Command Prompt** opens.
* Run one of the following commands:
    * Certutil
    
      ```certutil -hashfile [PATH\]85b-swing-gui-all.jar SHA256```
    * OpenSSL

      ```openssl sha256 [PATH\]85b-swing-gui-all.jar```

## Verify with Microsoft PowerShell

- Click **Start**, type **powershell**, and press Enter.

    **Windows PowerShell** opens.
- Run the following command:
    
    ```Get-FileHash [PATH\]85b-swing-gui-all.jar | Format-List```

