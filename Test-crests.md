# Create the Server's Truststore

## Use keytool to Create the Server's Truststore

Enter the command:

```
keytool -importkeystore -srckeystore client.pks -srcstoretype PKCS12 \
    -srcstorepass password \
    -destkeystore amqt3.ts -deststorepass password \
    -destalias aclient -alias 1
```

This creates the server's truststore (file amqt3.ts).  The file name is arbitrary, but will be coded in Active MQ's main configuration file.
