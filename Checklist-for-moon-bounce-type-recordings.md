1. Setup RSP boards with correct subbands:
* Log into each station (or use the lcurun script on kis001)
* Check the 36 subbands set by default:
  $rspctl --sdo 
RCU[93].subbands=1 x 36
[       591       593       595       597       599       601       603 
        605       607       609       611       613       615       617 
        619       621       623       625       627       629       631 
        633       635       637       639       641       643       645 
        647       649       651       653       655       657       659 
        661 ]

RCU[94].subbands=1 x 36
[       590       592       594       596       598       600       602 
        604       606       608       610       612       614       616 
        618       620       622       624       626       628       630 
        632       634       636       638       640       642       644 
        646       648       650       652       654       656       658 
        660 ]

RCU[95].subbands=1 x 36
[       591       593       595       597       599       601       603 
        605       607       609       611       613       615       617 
        619       621       623       625       627       629       631 
        633       635       637       639       641       643       645 
        647       649       651       653       655       657       659 
        661 ]

[lofarsys@CS002C ~]$

* Set the relevant subbands via the rspctl command. Note that the subband number to give to the command has to lie between 0-511, for the 512 available subbands per dipole.
So, for reception at 54 MHz, the subband to choose is: 54e6/195312.5 (=subband width) = 276.48 = 277

[lofarsys@CS002C ~]$ rspctl --sdo=277,277,277,277,277,277,277,277,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0
bits per sample=16
rcumask.count()=96
3; 144
setsdoack.timestamp=0 - Thu, 01 Jan 1970 00:00:00.000000  +0000
* Check if the subbands are set correctly:
[lofarsys@CS002C ~]$ rspctl --sdo

## On GPU02
* Check if data from all stations is arriving at the GPU network interface:
$~prasad/UniBoard_FP7/Aartfaac/trunk/Software/python/apps/aartfaac_sdo/eth2_packet_rate.py
585754 packets per second
29.095572688 Gbps

* For a manual run of the GPU correlator with correlated visibilities being transferred over the network to ads001, run this command:
$pprasad/gpu-corr/afaac_GPU_interface/src/run.rt.nodel.ads

The contents of this script are:
#!/bin/bash
tstamp=`date +%d%b%g_%H%M%S`;
echo $tstamp
DISPLAY=:0 PLATFORM="AMD Accelerated Parallel Processing" TYPE=GPU numactl -C 11-19 ~romein/projects/Triple-A/AARTFAAC/installed/AARTFAAC -p0 -n288 -t3072 -c64 -d0 -g0,1 -b16 -s8 -R1 -r604800 -i 10.99.100.1:53268,10.99.100.1:53276,10.99.100.1:53284,10.99.100.1:53292,10.99.100.1:53300,10.99.100.1:53308 -o tcp:10.144.6.12:5556,null:,null:,null:,null:,null:,null:,null:  2>&1 | tee gpucorr_$tstamp.log

Note that the correlator output is being stored in the gpucorr_$tstamp.log file.






