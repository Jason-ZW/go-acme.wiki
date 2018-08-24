# Let's Encrypt Support For Rio
`Rio` uses `Dynamic DNS` to expose services access, but only supports HTTP now.  If we want to support HTTPS, we need to introduce Let's Encrypt.

## Terminology
|   Term   |    Definition    |
|----------|------------------|
|   ACME Protocol   |Automatic Certificate Management Environment Protocol|
|   ACME Account|An ACME account resource represents a set of metadata associated with an account|
|   ACME Order  |An ACME order object represents a client's request for a certificate and is used to track the progress of that order through to issuance|
|   ACME Authorization |An ACME authorization object represents a server's authorization for an account to represent an identifier|
|   ACME Challenge | An ACME challenge object represents a server's offer to validate a client's possession of an identifier in a specific way|

## Features To Be Added
- `Dynamic DNS` need support for `DNS challenges (dns-01)`.
- `Rio` need add acme client to support `ACME protocol` which can communicate with `Let's Encrypt` server.

## Dynamic DNS’s Design
In order to add support for `DNS challenges (dns-01)`, `Dynamic DNS` needs to support two cases, the specific domain such as `(xxxx.lb.rancher.cloud)`, and the wildcard domain such as `(*.lb.rancher.cloud)`:
```
# The specific domain which needs a request to `Let's Encrypt ACME Server`. For example: x1.kahsdx.lb.rancher.cloud
# It can only support the certificate for this specific domain
// this acme challenge text record needs to be added to rdns-server
$ _acme-challenge.x1.kahsdx.lb.rancher.cloud


# The wildcard domain which needs a request to `Let's Encrypt ACME Server`. For example: *.kahsdx.lb.rancher.cloud
# It can support certificates for all subdomains, like x1.kahsdx.lb.rancher.cloud, x2.kahsdx.lb.rancher.cloud, and so on
// this acme challenge text record needed to be add on rdns-server
$ _acme-challenge.kahsdx.lb.rancher.cloud
```

The txt record also needs to be managed through `Dynamic DNS API` such like (get, create, update, delete, renew).

|   Operation   |    URL     | Method/JSON Payload |
| ------------- |  --------  | ------------------- |
| Create Domain TXT Record | /v1/domain/&lt;FQDN&gt;/txt |POST <br> <br>[Header] Token: Bearer XXX <br> <br> Payload: {"text": "xxxxxxxxxxxxxxx"} <br> <br> Returns: {"status":200,"msg":"", "data":{"fqdn":"_acme-challenge.aa.lb.rancher.cloud","text":"xxxxxxxxxxxxxxx","expiration":"2018-04-29T10:08:12.906557355Z"}}                 |
| Get Domain TXT Record    | /v1/domain/&lt;FQDN&gt;/txt | GET <br> <br>[Header] Token: Bearer XXX <br> <br> Returns: {"status":200,"msg":"","data":{"fqdn":"_acme-challenge.aa.lb.rancher.cloud","text":"xxxxxxxxxxxxxxx","expiration":"2018-04-29T09:46:18.078663181Z"}}|
| Update Domain TXT Record | /v1/domain/&lt;FQDN&gt;/txt | PUT <br> <br>[Header] Token: Bearer XXX <br> <br> Payload: {"text": "xxxxxxxxxxxxxxx"} <br> <br> Returns {"status":200,"msg":"","data":{"fqdn":"_acme-challenge.aa.lb.rancher.cloud","text":"xxxxxxxxxxxxxxx","expiration":"2018-04-30T01:03:40.870506511Z"}} |
| Delete Domain TXT Record | /v1/domain/&lt;FQDN&gt;/txt |DELETE <br> <br>[Header] Token: Bearer XXX|

The lifecycle of the `TXT` associated to the `FQDN`

This token is generated from the `POST /v1/domain` (Create Domain Operation)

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
/rdns/cloud/rancher/lb/zhibo/x1/_acme-challenge ----> /rdns/_txt/_acme-challenge/x1/zhibo/lb/rancher/cloud
```

## ACME Client In Rio
We prefer to use the ACME `v2` protocol because the `v2` protocol adds support for wildcard certificates.
`https://godoc.org/golang.org/x/crypto/acme` support for the ACME `v2` protocol is on processing, so we need to use `HTTP-Request` instead.

### Applying For Certificate Issuance Steps

```
directory
                                      |
                                      +--> newNonce
                                      |
          +----------+----------+-----+-----+------------+
          |          |          |           |            |
          |          |          |           |            |
          V          V          V           V            V
     newAccount   newAuthz   newOrder   revokeCert   keyChange
          |          |          |
          |          |          |
          V          |          V
       account       |        order --+--> finalize
                     |          |     |
                     |          |     +--> cert
                     |          V
                     +---> authorization
                               | ^
                               | | "up"
                               V |
                             challenge
```
- step1. generate an account key pair, the key is used to register with a CA and sign requests.
  - only need to do it once
  - key pair will be stored at the secure path
  - `ssh-keygen -t rsa -b 4096 -C "<your email>" -f letsencrypt -N ''`
- step2. register letsencrypt's account for Rio server
  - if there is no revoke account operation, only need to do it once
- step3. create letsencrypt's acme order for domains
  - one or wildcard domain can be pass to the create request
- step4. authorization and challenge domains
- step5. finalize letsencrypt's acme order
  - this will return a valid letsencrypt's certificate
- step6. revoke authorization

### Renew Certificates Steps

-  step1. verify the domain certificate whether expire or not (By default, the server will generate a 90 days certificate for us, and it is officially recommended to renew it within 60 days)
-  step2. re-execute applying certificates steps except register letsencrypt's account

## Reference Graph
![reference graph](https://github.com/Jason-ZW/go-acme/blob/master/doc/graph.jpg)

## Let's Encrypt Limitation

The main limit is Certificates per Registered Domain, (20 per week). A registered domain is, generally speaking, the part of the domain you purchased from your domain name registrar. For instance, in the name www.example.com, the registered domain is example.com. In new.blog.example.co.uk, the registered domain is example.co.uk. We use the Public Suffix List to calculate the registered domain.

If you have a lot of subdomains, you may want to combine them into a single certificate, up to a limit of 100 Names per Certificate. Combined with the above limit, that means you can issue certificates containing up to 2,000 unique subdomains per week. A certificate with multiple names is often called a SAN certificate, or sometimes a UCC certificate.

We also have a Duplicate Certificate limit of 5 certificates per week. A certificate is considered a duplicate of an earlier certificate if they contain the exact same set of hostnames, ignoring capitalization and ordering of hostnames. For instance, if you requested a certificate for the names [www.example.com, example.com], you could request four more certificates for [www.example.com, example.com] during the week. If you changed the set of names by adding [blog.example.com], you would be able to request additional certificates.

To make sure you can always renew your certificates when you need to, we have a Renewal Exemption to the Certificates per Registered Domain limit. Even if you’ve hit the limit for the week, you can still issue new certificates that count as renewals. An issuance request counts as a renewal if it contains the exact same set of hostnames as a previously issued certificate. This is the same definition used for the Duplicate Certificate limit described above. Renewals are still subject to the Duplicate Certificate limit. Also note: the order of renewals and new issuances matters. To get the maximum possible number of certificates, you must perform all new issuances before renewals during a given time window.

The Duplicate Certificate limit and the Renewal Exemption ignore the public key and extensions requested. A certificate issuance can be considered a renewal even if you are using a new key.

Note that the Renewal Exemption also means you can gradually increase the number of certificates available to your subdomains. You can issue 20 certificates in week 1, 20 more certificates in week 2, and so on, while not interfering with renewals of existing certificates.

Revoking certificates does not reset rate limits, because the resources used to issue those certificates have already been consumed.

There is a Failed Validation limit of 5 failures per account, per hostname, per hour. This limit is higher on our staging environment, so you can use that environment to debug connectivity problems.

The “/directory” endpoint and the “/acme” directory & subdirectories have an Overall Requests limit of 40 requests per second.

We have two other limits that you’re very unlikely to run into.

You can create a maximum of 10 Accounts per IP Address per 3 hours. You can create a maximum of 500 Accounts per IP Range within an IPv6 /48 per 3 hours. Hitting either account rate limit is very rare, and we recommend that large integrators prefer a design using one account for many customers.

You can have a maximum of 300 Pending Authorizations on your account. Hitting this rate limit is rare, and happens most often when developing ACME clients. It usually means that your client is creating authorizations and not fulfilling them. Please utilize our staging environment if you’re developing an ACME client.

For users of the ACME v2 API you can create a maximum of 300 New Orders per account per 3 hours.

## Reference Docs
- [Golang crypto acme client](https://godoc.org/golang.org/x/crypto/acme)
- [IETF acme protocol](https://tools.ietf.org/html/draft-ietf-acme-acme-13)
- [Let's encrypt rate-limits](https://letsencrypt.org/docs/rate-limits/)