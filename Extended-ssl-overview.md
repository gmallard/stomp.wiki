# SSL Enhancements Overview

This section indexes an overview to the SSL enhancements to be implemented in future 1.2.# stomp gem versions.  These enhancements are in progress or have already been completed on the current master branch.

We _assume_ here that the reader has sufficient knowledge of concepts like:

* Public Key Infrastructure (PKI) operation
* private keys
* public keys
* certificates
* Certificate Authorities (CAs)
* SSL handshake
* Certificate Signing Requests (CSRs)

If that is not the case, a suggested starting point is: [Wikipedia TLS Article](http://en.wikipedia.org/wiki/Transport_Layer_Security).

Additional technical information about SSL handshakes, and the various options available to SSL servers and clients should also be reviewed, and is available at [Verify Modes](http://www.openssl.org/docs/ssl/SSL_CTX_set_verify.html).

## Enhancement Goals

The goals of these enhancements are:

* retain compatibility with all current client code bases
* provide the capability for clients to exploit the entire functionality exposed by SSL

## Overview Information

Review the following pages to fully understand the scope of the enhancements to this gem.

* [SSL Use Cases](ssl-usecases)
* [1.1.# and 1.2.0 SSL Capability](ssl-120c)
* [1.2.1+ SSL Capability](ssl-121p)

## Creating Keys and Certificates for Testing

Review the following page for an example of setting up a test environment:

* [SSL Test Environment](ssl-testmain)
