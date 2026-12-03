**gcxp** comes with two command line programs: **consumer** and **producer** that can be used to demonstrated and test _gcxp_ applications.

# Building

```
mkdir build
cd build
cmake -G Ninja ..
ninja
```

# Running 

## TLS Configuration

To run the programs a TLS certificate and key pair will need to be created.

To do so create a CSR and private key via the following command (or equivalent):

`openssl req -batch -nodes -newkey rsa:4096 -sha256 -multivalue-rdn -subj "/CN=consumer.example.net/O=example/" -addext 'subjectAltName=DNS:consumer.example.net' -keyout key.pem > csr.pem`

Issue the certificate using the appropriate CA and export the entire certificate chain (both the issued certificate followed by the CA's certificate chain) into identity.pem.

Next export the CA's certificate to `trust.pem`.

Then create a `openssl.conf` file to specify this configuration.  Something like the following:

```
openssl_conf = openssl_init

[openssl_init]
ssl_conf = tls_conf

[tls_conf]
gcxp = identity

[identity]
RSA.Certificate = /path/to/identity.pem
PrivateKey   = /path/to/key.pem
VerifyCAFile = /path/to/trust.pem
```
This will need to be done, using appropriate DNS names, for both **consumer** and **producer**.

## Running Consumer

**Consumer** takes three arguments.

* _peer_ - hostname of the peer connecting to consumer
* _address_ - IP address for consumer to listen on
* _port_ - port number to listen on

The path to the openssl.conf will need to be passed using the OPENSSL_CONF

So the full command will be something like:

```
OPENSSL_CONF=/path/to/openssl.conf build/consumer/consumer peer.example.net 198.51.100.100 1077
``` 

## Running Producer

**Producer** takes three arguments.

* _peer_ - hostname of the peer to connect to
* _address_ - IP address of the peer to connect to
* _port_ - port number on the peer to connect to

The path to the openssl.conf will need to be passed using the OPENSSL_CONF

So the full command will be something like:

```
OPENSSL_CONF=/path/to/openssl.conf build/producer/producer peer.example.net 198.51.101.101 1077
``` 