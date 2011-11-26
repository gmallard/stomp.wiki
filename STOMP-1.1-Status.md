.h2 Current Status

The current status of STOMP 1.1 support is summarized here.

    * CONNECT logic: complete
    * DISCONNECT logic: complete
    * Heartbeat logic: complete

.h2 TODO List

    * add UTF-8 validation for required Ruby versions
    * add header encoding/decoding for 1.1+ protocols
    * add NACK verb
    * Transactions: BEGIN, COMMIT, ABORT - nothing to be done except above comments re: encoding/decoding.
    * SUBSCRIBE: require id.  Review all other logic.
    * UNSUBSCRIBE: require id. Review all other logic.

