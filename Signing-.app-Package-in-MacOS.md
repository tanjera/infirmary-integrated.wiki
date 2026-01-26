1. Need a Developer ID Application certificate installed... can see valid certificates with `security find-identity -p basic -v`

2. Need a password saved in the Keychain Access app... see https://stackoverflow.com/questions/64652704/how-to-notarize-an-macos-command-line-tool-created-outside-of-xcode for that

3. Have an entitlements.plist created with the following:

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>com.apple.security.cs.allow-jit</key>
      <true/>
    <key>com.apple.security.cs.allow-unsigned-executable-memory</key>
      <true/>
    <key>com.apple.security.cs.allow-dyld-environment-variables</key>
      <true/>
    <key>com.apple.security.cs.disable-library-validation</key>
      <true/>
  </dict>
</plist>

```

4. **The codesign command!**: `codesign --deep --force --options=runtime --entitlements ./entitlements.plist --sign "8B6C424C2D2FFDC69DB44E816CDA71941596EDBD" --timestamp ./infirmary-integrated-2.8.0-osx-x64.tar.gz`

5. Credentials should be stored using the "xcrun notarytool store-credentials "notarytool-password" --apple-id "ibi.keller@gmail.com" --team-id 5QKL3V72F3 --password <from_appleid.apple.com_stored_in_bitwarden!!>"

6. Convert .tar.xz to .zip file (`tar -xzvf <file>` then `zip -r infirmary-integrated-2.8.0-osx-x64.zip ./Infirmary\ Integrated.app Infirmary\ Integrated\ Scenario\ Editor.app`)

7. Submit to notary service [using this workflow](https://developer.apple.com/documentation/security/customizing-the-notarization-workflow#Upload-your-app-to-the-notarization-service) with `xcrun notarytool submit ./infirmary-integrated-2.8.0-osx-x64.zip --keychain-profile "notarytool-password" --wait`
