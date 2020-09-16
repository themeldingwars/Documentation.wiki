## NETWORK

* 234 - Socket 'matrix@**_LocalPort_**->**_RemoteIP:RemotePort_**' received error 234 (More data is available.(234))
* * This error means you sent too much data. For a given message the client was expecting X bytes and you sent more than X bytes. (This is after parsing, so dynamic arrays and variable size data structures are taken into account)