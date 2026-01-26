Need a Developer ID Application certificate installed... can see valid certificates with `security find-identity -p basic -v`

Need a password saved in the Keychain Access app... see https://stackoverflow.com/questions/64652704/how-to-notarize-an-macos-command-line-tool-created-outside-of-xcode for that

**The codesign command!**: `codesign --deep --force --options=runtime --entitlements ./entitlements.plist --sign "8B6C424C2D2FFDC69DB44E816CDA71941596EDBD" --timestamp ./infirmary-integrated-2.8.0-osx-x64.tar.gz`

