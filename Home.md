This is a forked repository. Have a look at
        "js's stomp wiki":/js/stomp
        for more information.

References
==========

The current specifications. See [Stomp Specifications](http://stomp.github.com).

Example Usage
=============

<pre><code class="ruby">
options="initialReconnectDelay=5000&randomize=false&useExponentialBackOff=false"
client = Stomp::Client.new("failover:(stomp+ssl://localhost:61612,stomp://remotehost:61613)?#{options}")</code></pre>

Read the code in tests and examples for further information.

Notes
=====

* Failover supported for n hosts
* SSL Support

Completed
=========

Stomp 1.1 support. See [Stomp 1.1 Status](wiki/STOMP-1.1-Status).

In Progress
===========

Enhanced and complete SSL support.  See [Enhanced SSL](wiki/extended-ssl-overview).
