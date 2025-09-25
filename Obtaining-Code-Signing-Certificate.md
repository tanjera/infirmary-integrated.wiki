https://support.certum.eu/en/how-to-activate-and-install-a-certum-code-signing-certificate-on-a-cryptographic-card-instructions/

Installing certificates from proCertum CardManager to Windows certificate manager (make sure CSP driver is used in proCertum!)
https://www.reddit.com/r/opensource/comments/1fsb1nl/instructions_for_using_windows_signtoolexe_w/
- Short story: Must use CSP to access private key via Windows, then click "Register Certificates" to import private & public key into Windows Certificate store.