# 1.1.# and 1.2.0 Operation

The ability to use SSL connections was added to the gem in version 1.1.3, and has essentially remained unchanged since that time.

## Connection Overview

SSL connections may be requested by either:

* Stomp::Client users
* Stomp::Connection users

A request for an SSL connection is requested by either:

* Using hashed style parameters, with a hash parameter of :ssl => true
* Using a URL style parameter requesting SSL: stomp+ssl://sslhost:port

### Hashed Parameter Example

    hash = { :hosts => [ 
        {:login => 'guest', :passcode => 'guest', :host => 'tjjackson', :port => 62614, :ssl => true},
        ]
    }
    c = Stomp::Connection.new(hash)

