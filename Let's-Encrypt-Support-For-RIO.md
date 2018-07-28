# Let's Encrypt Support For RIO
RIO uses Dynamic DNS to expose services access, but only supports HTTP now.  If we want to support HTTPS, we need to introduce Let's Encrypt.

## Features To Be Added
- `Dynamic DNS` need support for `DNS challenges (dns-01)`.
- `RIO` need add acme client to support `ACME protocol` which can communicate with `Let's Encrypt` server.

## Dynamic DNS’s Design
In order to add support for `DNS challenges (dns-01)`, `Dynamic DNS` require providing a DNS TXT Record at a given path on your domain, such like (_acme-challenge.xxx;). The TXT Record support wildcard domain (_acme-challenge.*.xxx;).The TXT Record also need to be managed through `Dynamic DNS API` such like (get, create, update, delete, renew).

|   Operation   |    URL     | Method/JSON Payload |
| ------------- |  --------  | ------------------- |
| Create Domain TXT Record | /v1/domain/txt |POST <br> <br> Payload: {fqdn:"_acme-challenge.aa.lb.rancher.cloud", "text": "xxxxxxxxxxxxxxx"} <br> <br> Returns: {"status":200,"msg":"", "token": "abcfdssadasd", "data":{"fqdn":"_acme-challenge.aa.lb.rancher.cloud","text":"xxxxxxxxxxxxxxx","expiration":"2018-04-29T10:08:12.906557355Z"}}                 |
| Get Domain TXT Record    | /v1/domain/&lt;FQDN&gt;/txt | GET <br> <br> Returns: {"status":200,"msg":"","data":{"fqdn":"_acme-challenge.aa.lb.rancher.cloud","text":"xxxxxxxxxxxxxxx","expiration":"2018-04-29T09:46:18.078663181Z"}}|
| Renew Domain TXT Record | /v1/domain/&lt;FQDN&gt;/txt/renew | PUT <br> <br>[Header] Token: Bearer XXX <br> <br> Returns:  {"status":200,"msg":"","data":{"fqdn":"_acme-challenge.aa.lb.rancher.cloud","text":"xxxxxxxxxxxxxxx","expiration":"2018-05-29T09:46:18.078663181Z"} |
| Update Domain TXT Record | /v1/domain/&lt;FQDN&gt;/txt | PUT <br> <br>[Header] Token: Bearer XXX <br> <br> Payload: {"text": "xxxxxxxxxxxxxxx"} <br> <br> Returns {"status":200,"msg":"","data":{"fqdn":"_acme-challenge.aa.lb.rancher.cloud","text":"xxxxxxxxxxxxxxx","expiration":"2018-04-30T01:03:40.870506511Z"}} |
| Delete Domain TXT Record | /v1/domain/&lt;FQDN&gt;/txt |DELETE <br> <br>[Header] Token: Bearer XXX|

The token received in the create domain txt record call should be passed as a bearer token in all subsequent calls to update and delete. The implementation of the DNS service should leverage something like CoreDNS.

Because `Dynamic DNS` uses `ETCD` to store `A/AAAA` records, so there's a problem creating `TXT Record` for an existing domain. For example:
```
# one domain A/AAAA record is stored on etcd
$ etcdctl set /rdns/cloud/rancher/lb/zhibo/x1 '{"host":"1.1.1.1"}'
{"host":"1.1.1.1"}

# then store the _acme-challenge.x1.zhibo.lb.rancher.cloud txt record on etcd
$ etcdctl set /rdns/cloud/rancher/lb/zhibo/x1/_acme-challenge '{"text":"xxxxxxx"}'
Error:  104: Not a directory (/rdns/cloud/rancher/lb/zhibo/x1) [18]
```
In order to solve this problem, we need to change the source code of CoreDNS. For the DNS challenge request, we will convert the domain name into another format to avoid the above problem. Such as:
```
/rdns/cloud/rancher/lb/zhibo/x1/_acme-challenge ----> /rdns/_txt/cloud/rancher/lb/zhibo/x1/_acme-challenge
```

## RIO Need Add ACME Client
We prefer to use the ACME `v2` protocol because the `v2` protocol adds support for wildcard certificates.
`https://godoc.org/golang.org/x/crypto/acme` support for the ACME `v2` protocol is on processing, so we need to use `HTTP-Request` instead.

The following steps need to be implemented:
- Register account
  - To communicate with the Let's Encrypt CA's acme server, the client must be registered with a private/public key pair(Account).
- Authorization & Requesting challenges
  - After registered account next step is challenge domain, this because Let's encrypt requires you to specify a valid domain. We use DNS challenge (dns-01) and Dynamic DNS complete the challenge.
- Creating a certificate request
  - The request contains necessary information such like which domain we want to issue the certificate.
- Requesting a certificate
  - Request to Let's Encrypt server, the server will response certificates.
- Fetch a certificate
  - Request to Let's Encrypt server with given cert URL, the server will return the specified certificate.
- Renew a certificate
  - By default, the server will generate a 90 days certificate for us, and it is officially recommended to renew it within 60 days, so we also need to add the renew function.
- Revoke authorization
  - After issue certificates from Let's Encrypt server, we need to revoke the authorization. After revoking the authorization, we need Re-Authorization and Re-Challenges when you want to issue certificates again.
- Revoke certificate
  - We also need to provide revoke certificate function for some special scenarios

## Reference Docs
- [Golang crypto acme client](https://godoc.org/golang.org/x/crypto/acme)
- [IETF acme protocol](https://tools.ietf.org/html/draft-ietf-acme-acme-01)
- [Let's encrypt rate-limits](https://letsencrypt.org/docs/rate-limits/)