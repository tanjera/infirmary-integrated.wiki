https://support.certum.eu/en/how-to-activate-and-install-a-certum-code-signing-certificate-on-a-cryptographic-card-instructions/

Installing certificates from proCertum CardManager to Windows certificate manager (make sure CSP driver is used in proCertum!)
https://www.reddit.com/r/opensource/comments/1fsb1nl/instructions_for_using_windows_signtoolexe_w/
- Short story: Must use CSP to access private key via Windows, then click "Register Certificates" to import private & public key into Windows Certificate store.

<img width="1197" height="847" alt="image" src="https://github.com/user-attachments/assets/f8bee15e-84a2-4aee-be4a-75b738e166a3" />

Note re image: "Register Certificates" button only appears when using the CSP driver. After registering to the Certificate Store, the icon next to "Open Source Developer" has both a certificate *and* a key indicating public and private keys are registered for signing.