## Architecture
### Physical
* Server process (acontrol) running as a plugin under the twisted python framework on the LOFAR Master Control Unit (MCU).
* Access to AARTFAAC station LCUs over pssh for station level (rspctl) operations.
* Client processes (aclient) running as daemons monitoring a known port on:
1. Correlator machines (agc001/agc002)
2. Calibration pipeline machines (ais00[2-7]), a subset of which is used for processing the incoming subbands.
3. Atv for creating the live youTube channel.

### Logical
* Communication between server and clients over TCP.
* Clients execute preformed binaries on the client machines on command from the server.
* A simple protocol is used to communicate the command line parameters between the server and the clients.



### Access
* Create an account on portal.lofar.eu, ask [Teun Grit](mailto://grit@astron.nl) to copy your ssh public key onto the acontrol@mcu001 account.
* Log onto <user>@portal.lofar.eu
* log onto acontrol@mcu001

### Build process
* cd ~/aartfaac-control
* python setup.py install --user
* The installation is carried out in the TODO.

### Running the acontrol server
* To kill an existing control system thread:
    `$ps -ef | grep twistd
acontrol 12285 25602  0 09:57 pts/7    00:00:00 grep --color=auto twistd
acontrol 26126     1  0 Apr13 ?        00:00:28 /usr/bin/python /usr/bin/twistd -l acontrol.log acontrol --config-dir /opt/aartfaac/data 
  $ kill -9 26126
    `
* To run the control system:
`/usr/bin/python /usr/bin/twistd -l /opt/aartfaac/var/log/acontrol.log acontrol --config-dir /opt/aartfaac/data`
- To examine logging messages from the control system:
`tail /opt/aartfaac/var/log/acontrol.log`