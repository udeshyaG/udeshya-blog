---
date: '2026-11-29T23:06:40+05:30'
draft: true
title: "Debugging Nginx SSL Alert Number 40"
summary: "Nginx, TLS Handshake, SNI and Upstream Proxying"
---

ONCALL ALERT!! 502s on our Nginx proxy. We found this in Nginx error logs

```
2026/12/03 17:43:19 [error] 334987#334987: *7 SSL_do_handshake() failed (SSL: error:0A000410:SSL routines::ssl/tls alert handshake failure:SSL alert number 40) while SSL handshaking to upstream
```

Hmm.. SSL related alert. Let recap how TLS handshake works

{{< youtube 25_ftpJ-2ME >}}

1. ClientHello: The client announces its supported TLS version, cipher suites. 

2. ServerHello: The server selects a mutually supported TLS version and cipher suite.

3. Server Certificate: The server sends a digital certificate signed by a trusted CA. 

4. Verification and Key Exchange: The client validates the certificate's signature, expiration and domain name. Then both sides independently derive a shared session key. 


Because the server must present its certificate before any HTTP request arrives, a server hosting multiple HTTPS domains on one IP relies on SNI: a plaintext domain field inside ClientHello telling the server which certificate to present.



## Nginx's dual role as Reverse Proxy

When Nginx proxies HTTPS traffic to an HTTPS upstream, it does not pass a single encrypted tunnel straight through. Instead it runs two independent TLS handshakes. 

1. Client -> Nginx: Nginx acts as the TLS server, presents its own certificate and decrypts incoming requests.

2. Nginx -> Upstream: Nginx opens a new TCP connection to upstream and acts a TLS client constructing a brand new ClientHello

By default Nginx leaves SNI disabled (`proxy_ssl_server_name off;`)


## But what about `proxy_set_header Host` ?

But we had set `proxy_set_header Host <upstream>`. But this does not tell the upstream which certificate to serve. 

| Directive | Connection stage | Purpose |
| :--- | :---: | ---: |
| `proxy_ssl_server_name` | Stage 1: TLS Handshake | Sends the domain name via SNI in ClientHello so that the upstream picks the right SSL certificate |
| `proxy_set_header Host` | Stage 2: HTTP request | Sent inside the encrypted tunnel so the upstream routes the request to the right virtual host |

If the upstream requires SNI and Nginx omits it, the upstream drops the connection with Alert 40 before Nginx ever sends the `Host` header


## Configuring `proxy_ssl_server_name and proxy_ssl_name`

These 2 directives control SNI on the outbound handshake

1. `proxy_ssl_server_name on;`: enables the SNI extension in Nginx's outbound `ClientHello`.

2. `proxy_ssl_name example.com;` : overrides the hostname sent in SNI.

By default, `proxy_ssl_name` uses `$proxy_host` - whatever appears right after `https://` in proxy pass. We must set `proxy_ssl_name` explicitly whenever `proxy_pass` points to an IP address or an `upstream {}` block name

```
location /api/ {
    proxy_pass http://upstream_backend;

    # Stage 1: TLS handshake (SNI)
    proxy_ssl_server_name on;
    proxy_ssl_name example.com;

    # Stage 2: HTTP request routing
    proxy_set_header Host example.com
}
```

## Dynamic `proxy_pass` with variables

If the configration stores the domain in a variable:

```
set $backend_var example.com;
proxy_pass https://$backend_var;
proxy_ssl_server_name on;
```

In this case `proxy_ssl_server_name on;` is enough and `proxy_ssl_name` is not required. Nginx evaluates $proxy_host dynamically at runtime (strips any trailing port) to populate SNI. 

`proxy_ssl_name` value is necessary if upstream block is used or if the upstream has been specified as an IP address.


## Reasons why this broke without client-side changes

Our nginx config was untouched and we suddenly received SSL alert 40. There could have been multiple changes on the upstream side:

1. Upstream moved behind a CDN or load balancer: Platforms like Cloudflare host thousands of domains on shared IPs and reject non-SNI handshakes immediately.

2. Upstream removed default SSL certificate: The upstream previously served a fallback certificate for non-SNI requests, then added another domain or enabled strict SNI enforcement.


## Verification with `openssl`

We ran these commands to verify that the issue is related to SNI

```
# mimics default Nginx (no SNI)
openssl s_client -connect upstream.example.com:443 -noservername

openssl s_client -connect upstream.example.com:443 -servername upstream.example.com
```

The first command failed with `Alert handshake failure` and the second provided the upstream's certificate chain. Thus SNI was confirmed as the cause. 