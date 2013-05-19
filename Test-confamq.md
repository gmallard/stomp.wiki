# Configure Active MQ

## Prepare AMQ Truststore

If you have changed the default name of the AMQ truststore, modify the following rename accordingly.

* Copy the file _amqt3.ts_ to $ACTIVEMQ_HOME/conf
* Rename (or symlink) file _amqt3.ts_ to _broker.ts_

## Prepare AMQ Keystore

If you have changed the default name of the AMQ keystore, modify the following rename accordingly.

* Copy the file _amqt3.ks_ to $ACTIVEMQ_HOME/conf
* Rename (or symlink) file _amqt3.ks_ to _broker.ks_

## Configure AMQ for STOMP Operations

Configure AMQ for STOMP and SSL operations by providing an appropriate _transportConnector_ in $ACTIVEMQ_HOME/conf/activemq.xml.

You have two choices:

### AMQ is configured to _not demand_ client certificates

Use this in configuration:

    <transportConnector name="stomp+ssl" 
        uri="stomp+ssl://0.0.0.0:61612?trace=true"/>

With this configuration, the client should be able to use any of the four SSL Use Cases when connecting.

### AMQ is configured to _demand_ client certificates

Use this in configuration:

    <transportConnector name="stomp+ssl" 
        uri="stomp+ssl://0.0.0.0:61612?trace=true&amp;needClientAuth=true"/>

With this configuration, the client _must_ use only Use Case 3 or 4 when connecting.  Attempts to use Use Case 1 or 2 _should_ fail.

## Restart AMQ

Check AMQ logs for any errors.

