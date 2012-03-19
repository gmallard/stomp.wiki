# 1.2.1+ Operation

The enhancements being added to the gem will allow a client to request operation for Use Cases 2, 3, and 4 as described: [SSL Use Cases](ssl-usecases).

## Implementation Overview

A new Stomp::SSLParams class is being added to the gem.  An instance of this class will be used to control SSL operation.  In the general case, client code will:

* Initialize an SSLParams instance with required data
* Initialize a hash for connection parameters
* Set the :ssl hash parameter to the SSLParams instance
* Use a the hash parameter style connection

### Environment Requirements

To use this functionality, a number of environmental requirements exist.  A (possibly incomplete) list is:

* The STOMP server must be configured properly for the functionality being used by the client
* Signed certificates are required (you may sign certificates with your own CA, but they must be signed)
* For Use Cases 3 and 4, you must have available the certificate of the CA that signed your server's certification
* For Use Cases 2 and 4, you must have your client's certificate _and_ private key

## SSLParams Examples

### Use Case 2

    client_cert_file = "/some/location/Client.crt"
    client_key_file = "/private/data/Client.key"
    ssl_params = Stomp::SSLParams.new(:cert_file => client_cert_file,
        :key_file => client_key_file)

### Use Case 3

    servers_CA_cert = "/some/location/TestCA.crt"
    ssl_params = Stomp::SSLParams.new(:ts_file => servers_CA_cert)


### Use Case 4

    client_cert_file = "/some/location/Client.crt"
    client_key_file = "/private/data/Client.key"
    servers_CA_cert = "/some/location/TestCA.crt"
    ssl_params = Stomp::SSLParams.new(:cert_file => client_cert_file,
        :key_file => client_key_file,
        :ts_files => servers_CA_cert)

## Connecting

    ssl_params = ...... # As above
    hash = { :hosts => [ 
       {:login => 'guest', :passcode => 'guest', :host => 'tjjackson', :port => 61612, 
        :ssl => ssl_params}, # Params are passed here
      ]
    }
    c = Stomp::Connection.new(hash)

You are encouraged to review the code in _connection.rb_ in order to understand fully how the gem uses these parameters.

## Notes on Ciphers

When using :ssl => Stomp::SSLParams.new(...), the gem by default will use the ciphers list specified in Stomp::DEFAULT_CIPHERS.  Testing experience shows that this works well across a variety of Ruby releases.

If a different ciphers list is required, there are two choices:

1. A custom ciphers list supplied by the client.
2. The Ruby verions's default ciphers list

## Custom Ciphers List

Create a lost of ciphers in the format required by OpenSSL.  See the OpenSSL documentation for the required format.  See Stomp::DEFAULT_CIPHERS for an example.  Then code:

```ruby
ssl_params = Stomp::SSLParams.new(:ciphers => custom_list, ...)
```

## Ruby's Default Ciphers List

Create an SSLParams instance using:

```ruby
ssl_params = Stomp::SSLParams.new(:use_ruby_ciphers => true, ...)
```

In this case, any ciphers specified using :ciphers => are ignored.
 