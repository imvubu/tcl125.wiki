

1.
When manually configuring the IP address of the RPi to communicate with the Mesa board it is necessary to use the ip command rather than ifconfig in order to get the correct routing table entry made automatically.

You will need to run the script ip.sh this should be run at start up where possible 
`ip address add 10.10.10.1/8 dev eth0`



2.
To configure the PI to connect to the network xxxxxxx




