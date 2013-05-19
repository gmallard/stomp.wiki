# Test Client Connections

Copy the gem ssl examples to a directory where they can be modified.

Change the path names for the client certificate and the Test CA certificate as appropriate for your system.

When AMQ is configured _without_ <b>needClientAuth=true</b> all four ssl samples should run.

When AMQ is configured _with_ <b>needClientAuth=true</b> samples 3 and 4 only should run.
