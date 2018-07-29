# Let's Encrypt Support For Rio
`Rio` uses `Dynamic DNS` to expose services access, but only supports HTTP now.  If we want to support HTTPS, we need to introduce Let's Encrypt.

## Features To Be Added
- `Dynamic DNS` need support for `DNS challenges (dns-01)`.
- `Rio` need add acme client to support `ACME protocol` which can communicate with `Let's Encrypt` server.

## Dynamic DNS’s Design
In order to add support for `DNS challenges (dns-01)`, `Dynamic DNS` require providing a specific domain or wildcard domain txt record such as `_acme-challenge.<domain or subdomain>`. The txt record also needs to be managed through `Dynamic DNS API` such like (get, create, update, delete, renew).

|   Operation   |    URL     | Method/JSON Payload |
| ------------- |  --------  | ------------------- |
| Create Domain TXT Record | /v1/domain/txt |POST <br> <br> Payload: {fqdn:"_acme-challenge.aa.lb.rancher.cloud", "text": "xxxxxxxxxxxxxxx"} <br> <br> Returns: {"status":200,"msg":"", "data":{"fqdn":"_acme-challenge.aa.lb.rancher.cloud","text":"xxxxxxxxxxxxxxx","expiration":"2018-04-29T10:08:12.906557355Z"}}                 |
| Get Domain TXT Record    | /v1/domain/&lt;FQDN&gt;/txt | GET <br> <br> Returns: {"status":200,"msg":"","data":{"fqdn":"_acme-challenge.aa.lb.rancher.cloud","text":"xxxxxxxxxxxxxxx","expiration":"2018-04-29T09:46:18.078663181Z"}}|
| Renew Domain TXT Record | /v1/domain/&lt;FQDN&gt;/txt/renew | PUT <br> <br>[Header] Token: Bearer XXX <br> <br> Returns:  {"status":200,"msg":"","data":{"fqdn":"_acme-challenge.aa.lb.rancher.cloud","text":"xxxxxxxxxxxxxxx","expiration":"2018-05-29T09:46:18.078663181Z"} |
| Update Domain TXT Record | /v1/domain/&lt;FQDN&gt;/txt | PUT <br> <br>[Header] Token: Bearer XXX <br> <br> Payload: {"text": "xxxxxxxxxxxxxxx"} <br> <br> Returns {"status":200,"msg":"","data":{"fqdn":"_acme-challenge.aa.lb.rancher.cloud","text":"xxxxxxxxxxxxxxx","expiration":"2018-04-30T01:03:40.870506511Z"}} |
| Delete Domain TXT Record | /v1/domain/&lt;FQDN&gt;/txt |DELETE <br> <br>[Header] Token: Bearer XXX|

The token should be passed as a bearer token in all subsequent calls to update, put and delete. The implementation of the DNS service should leverage something like `CoreDNS`.

Because `Dynamic DNS` uses `ETCD` to store `A/AAAA` records, so there's a problem creating `TXT Record` for an existing domain. For example:
```
# one domain A/AAAA record is stored on etcd
$ etcdctl set /rdns/cloud/rancher/lb/zhibo/x1 '{"host":"1.1.1.1"}'
{"host":"1.1.1.1"}

# then store the _acme-challenge.x1.zhibo.lb.rancher.cloud txt record on etcd
$ etcdctl set /rdns/cloud/rancher/lb/zhibo/x1/_acme-challenge '{"text":"xxxxxxx"}'
Error:  104: Not a directory (/rdns/cloud/rancher/lb/zhibo/x1) [18]
```
In order to solve this problem, we need to change the source code of `CoreDNS`. For the DNS challenge request, we will convert the domain name into another format to avoid the above problem. Such as:
```
/rdns/cloud/rancher/lb/zhibo/x1/_acme-challenge ----> /rdns/_txt/cloud/rancher/lb/zhibo/x1/_acme-challenge
```

## Rio Need Add ACME Client
We prefer to use the ACME `v2` protocol because the `v2` protocol adds support for wildcard certificates.
`https://godoc.org/golang.org/x/crypto/acme` support for the ACME `v2` protocol is on processing, so we need to use `HTTP-Request` instead.

### Applying For Certificate Issuance Steps

- step1. register letsencrypt's account for Rio server
  - if there is no update or revoke operation, only need to do it once
- step2. create letsencrypt's acme order for domains
  - one or wildcard domain can be pass to the create request
- step3. authorization and challenge domains
- step4. finalize letsencrypt's acme order
  - this will return a valid letsencrypt's certificate
- step5. revoke authorization

### Renew Certificates Steps

-  step1. verify the domain certificate whether expire or not
-  step2. re-execute applying certificates steps

## Reference Graph
![reference graph](https://github.com/Jason-ZW/go-acme/blob/master/doc/graph.jpg)

## Reference Docs
- [Golang crypto acme client](https://godoc.org/golang.org/x/crypto/acme)
- [IETF acme protocol](https://tools.ietf.org/html/draft-ietf-acme-acme-13)
- [Let's encrypt rate-limits](https://letsencrypt.org/docs/rate-limits/)