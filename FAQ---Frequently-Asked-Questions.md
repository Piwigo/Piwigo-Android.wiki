Usual problems reported by users are documented here:
**SSLHandshakeException**
`javax.net.ssl.SSLHandshakeException: java.security.cert.CertPathValidatorException: Trust anchor for certification path not found.`
This happens often if [Let's Encrypt](https://letsencrypt.org/) certificates are used and on the server the intermediate certificate is not installed correctly. You might need to reference fullchain.pem instead of plainly cert.pem or give chain.pem as additional certificate file.

You can check the server setup with one of the SSL-checkers, e.g. [SSL Shopper](https://www.sslshopper.com/ssl-checker.html) or [Qualis SSL Server Test](https://www.ssllabs.com/ssltest/).