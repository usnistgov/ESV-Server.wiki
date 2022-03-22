## Windows 10

1. In Chrome, open the main menu by clicking the three-dots in the task bar and select "settings"

2. On the lefthand menu, select "Security and Privacy", then select "Security" in the main window

3. Scroll down and select "Manage Certificates"

4. Select "Import" and upload your pfx file.  You may have to select "All File Types".  The "personal" store should work fine.

5. Open Chrome and navigate to the website. Select your certificate from the list.  If you cannot easily differentiate once certificate from another, the "serial" column in Chrome's popup can be helpful.  To find your serial number, right-click your original .cer file and open in Windows.  The serial number will be in the "details" pane.

## MacOS Big Sur

1. Generate a p12 from your crt and key. A password is recommended.

```
openssl pkcs12 -export -out my-cert.p12 -inkey my-cert.key -in my-cert.crt
```

2. Import the p12 file into Keychain Access. File -> Import Items -> my-cert.p12. You will be prompted for a password to import the file.

3. Find the record in Keychain Access. Right click -> New Identity Preference

4. Enter the URL and save. 

5. Open Chrome and navigate to the website. Select your certificate from the list. You will be prompted for your password again (this may be your system password).
