The current status of STOMP 1.1 support is summarized here.

    * CONNECT logic: complete.  Client required headers are enforced and validated.
    * DISCONNECT logic: complete.  Heartbeat threads shutdown if necessary.
    * Heartbeat logic: complete.  With tests.  We will see how this behaves in the real world.

Significant changes for STOMP 1.1 support:

    * Initial experiments indicate that support for Ruby 1.8.6 can be continued, however
      this is subject to change as work towards STOMP 1.1 continues.  We will keep you posted.
      Please upgrade to 1.9.

TODO List
=========

    * add appropriate UTF-8 validation of headers.
    * add header encoding/decoding for 1.1+ protocols per the STOMP 1.1 specification
     Note: CONNECT and CONNECTED frames are excluded, 
     [Reference]:(http://stomp.github.com/stomp-specification-1.1.html#Value_Encoding).
    * add NACK verb, version check same.
    * Transactions: BEGIN, COMMIT, ABORT - nothing to be done except above comments re: 
      header encoding/decoding.
    * SUBSCRIBE: require id.  Review all other SUBSCRIBE logic.  This will be the challenge, 
      along with UNSUBSCRIBE.
    * UNSUBSCRIBE: require id. Review all other UNSUBSCRIBE logic.
