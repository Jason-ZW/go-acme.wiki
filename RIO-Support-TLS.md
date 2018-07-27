# RIO Support TLS
To enable TLS support on your ingress, you need to get a certificate (a type of file) from a Certificate Authority (CA). `Let's Encrypt` is a CA which using `ACME protocol` to control the Domain Certificates.
So `Dynamic DNS` & `RIO` need additional support for the `Let's Encrypt`.

## Features to be added
- `Dynamic DNS` need support for `DNS challenges (dns-01)`.
- `RIO` need support `ACME protocal` to communicate with `Let's Encrypt` server.

## Dynamic DNS’s Design
In order to add support for `DNS challenges (dns-01)`, `Dynamic DNS` require provising an DNS TXT record at a given path on your domain, such like (_acme-challenge.<domain>). The TXT record also need to be manage through `Dynamic DNS API` such like (get, create, renew, delete).




