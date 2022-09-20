1. Create a code-signing request (CSR) using the browser tool (e.g. FireFox, Chrome): **save this!- this will be the keypair's private key in .key format- it is a private key in human-readable text blocks of hashing**
2. Upload the CSR (private key), complete the ordering and validation steps.
3. Download the issued partial certificate (called 'CollectCCC', can use FireFox, Chrome, w/e- it's just a file download) **this will be the keypair's public key; it is in .p7s format**, even though the file does not have an extension when downloaded.
4. Use the following commands to convert the .p7s file to .pem, then combine the .pem and .key into a .pfx certificate

```
openssl pkcs7 -inform der -in CollectCCC -print_certs -out CollectCCC.pem
openssl pkcs12 -export -out certificate.pfx -inkey code-signing-request.key -in CollectCCC.pem
```

The resulting certificate.pfx is the full keypair that can be imported into Windows (for using signtool.exe) and should be saved and password protected!

References:

https://stackoverflow.com/questions/64499198/convert-a-code-signing-certificate-from-sectigo-comodo-into-a-pfx-file-that-is