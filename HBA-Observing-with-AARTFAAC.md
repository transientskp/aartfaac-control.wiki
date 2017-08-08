## Introduction
AARTFAAC can be used to carry out HBA observations. Since the real-time calibration pipeline only operates on LBA_OUTER modes, HBA observations imply recording tile level correlations to disk. These are written out in a binary format, which can be converted into a MeasurementSet for further processing using LOFAR tools.

## Mode of Observing
AARTFAAC piggy backs on LOFAR, so a regular LOFAR HBA observation should be scheduled for us to carry out HBA recording. The schedule can be checked with the LOFAR [schedule](http://www.astron.nl/radio-observatory/observing/cycles-allocations-and-observing-schedules/cycles-allocations-and-observ). An AARTFAAC configuration file can be created by the user and posted to the AARTFAAC team. 

Once manually checked, the configuration file is loaded into the control software for scheduling the observation. At the scheduled time, the control system schedules a run of the correlators for a time corresponding to that of the LOFAR observation.  The correlators and the receivers (simply ```netcat```) are fired, they receive UDP station data, and send out visibilities over the network on TCP. These are received by multiple nodes, which dump the visibilities to disk. The resulting binary files can then be moved to an appropriate location by the user.

## Scheduling an observation
Please follow these steps in order to schedule your HBA observation.
1. Ask for an account on our recording head node (ais001.control.lofar), which in turn gives access to the other recording nodes.
2. Compose a text file with your observational parameters, most importantly, the activation time. Multiple, non-overlapping configurations can be created, they are queued for scheduling by the control system.
3. [email](mailto:m.j.kuiack@uva.nl) your config. file to the AARTFAAC group, and wait for a manual confirmation.
4. If necessary, check the generated logs of your observation for consistency of subband, correlator config options etc.
5. Move out your data ASAP to your own machines.
6. Install the [aartfaac-tools](https://github.com/transientskp/aartfaac-tools) and the [lofarstationdata](https://github.com/hsuyeep/lofarstationdata) packages for checks and to convert the binaries to a MeasurementSet.
7. Check the amount of missing data using the  ```gputimecheck``` tool:

    Usage: gputimecheck [OPTION]...
    Run a time check on recorded visibilities.
    Example: gputimecheck -p 2 -a 288 -c 63 -f /path/to/rawvisibilities.vis
    -h	display this help message and exit
    -p	Number of polarizations in the file.
    -a	Number of antennas
    -c	Number of channels
    -f	filename to read

8. Convert the dataset to a MeasurementSet using the lofarstationdata package. This is discussed more [here](https://github.com/transientskp/aartfaac-calibration-pipeline/wiki/Carrying-out-an-AARTFAAC-observation-in-manual-mode#converting-the-recorded-raw-visibilities-to-a-measurementset).

## Configuration file sample and parameters
The configuration is specified via a JSON file consisting of parameter value pairs.
 
    {
      "starttime": "2017-08-07 11:07:00",
      "email": [
        "hsuyeep@gmail.com"
      ],
      "hba": {
        "modes": ["hba_inner"]
      },
      "bitmode": 16,
      "subbands": ["200","201","202","203","204","205","206","207",
                   "224","225","226","227","228","229","230","231"],
      "programs": {
        "correlators": {
          "argv": {
            "A": "0:6",
            "C": "63",
            "b": "16",
            "d": "0",
            "g": "0-9",
            "m": "9",
            "c": "256",
            "O": "0:4,1:4",
            "n": "288",
            "p": "1",
            "s": "8",
            "t": "768",
            "N": "4-11,28-35/16-23,40-47"
          },
          "instances": [
            {
              "name": "agc001",
              "address": "10.144.6.11:45000",
              "argv": {
                "i":
    "10.195.100.1:53269,10.195.100.1:53277,10.195.100.1:53285,10.195.100.1:53293,10.195.100.1:53301,10.195.100.1:53309"
              }
            },
            {
              "name": "agc002",
              "address": "10.144.6.31:45000",
              "argv": {
                "i":
    "10.195.100.3:53268,10.195.100.3:53276,10.195.100.3:53284,10.195.100.3:53292,10.195.100.3:53300,10.195.100.3:53308"
              }
            }
          ]
        },
        "vissinks": {
          "instances": [
            {
              "name": "ais002-nc-0",
              "address": "10.144.6.15:45003",
              "input": "10.195.100.30:4000"
            },
            {
              "name": "ais002-nc-1",
              "address": "10.144.6.15:45004",
              "input": "10.195.100.30:4001"
            },
            {
              "name": "ais002-nc-2",
              "address": "10.144.6.15:45005",
              "input": "10.195.100.30:4002"
            },
            {
              "name": "ais003-nc-0",
              "address": "10.144.6.16:45003",
              "input": "10.195.100.40:4000"
            },
            {
              "name": "ais003-nc-1",
              "address": "10.144.6.16:45004",
              "input": "10.195.100.40:4001"
            },
            {
              "name": "ais003-nc-2",
              "address": "10.144.6.16:45005",
              "input": "10.195.100.40:4002"
            },
            {
              "name": "ais004-nc-0",
              "address": "10.144.6.17:45003",
              "input": "10.195.100.50:4000"
            },
            {
              "name": "ais004-nc-1",
              "address": "10.144.6.17:45004",
              "input": "10.195.100.50:4001"
            },
            {
              "name": "ais004-nc-2",
              "address": "10.144.6.17:45005",
              "input": "10.195.100.50:4002"
            },
            {
              "name": "ais005-nc-0",
              "address": "10.144.6.18:45003",
              "input": "10.195.100.60:4000"
            },
            {
              "name": "ais005-nc-1",
              "address": "10.144.6.18:45004",
              "input": "10.195.100.60:4001"
            },
            {
              "name": "ais005-nc-2",
              "address": "10.144.6.18:45005",
              "input": "10.195.100.60:4002"
            },
            {
              "name": "ais006-nc-0",
              "address": "10.144.6.19:45003",
              "input": "10.195.100.70:4000"
            },
            {
              "name": "ais006-nc-1",
              "address": "10.144.6.19:45004",
              "input": "10.195.100.80:4001"
            },
            {
              "name": "ais007-nc-0",
              "address": "10.144.6.20:45003",
              "input": "10.195.100.80:4000"
            },
            {
              "name": "ais007-nc-1",
              "address": "10.144.6.20:45004",
              "input": "10.195.100.80:4001"
            }
          ]
        }
      }
    }

The ```starttime``` is the most important, and specifies when the configuration becomes active.
The ```subbands``` specifies the 16 (or 32) subbands that will be recorded to disk.
The ```correlator``` argv configures the correlator. Here, the ```-m``` option is 9 (1001) for XX and YY pol recording, and 15 (1111) for recording all 4 pols. The ```-C``` option specifies the number of output channels, default is 63. The ```-n``` option is 288 for AARTFAAC-6, and 576 for AARTFAAC-12. The ```-t``` option specifies the time integration in units of internal buffers. 768 corresponds to 1 sec. integration, 1536 would be two sec. integration etc. The specification of the instances need not be touched.

The ```vissinks``` are the sinks of the generated visibilities. The default is to spread the recording of the 16 availablae subbands over the 6 available machines (```ais00[2-7]```). This is done by recording 3 subbands to each of ```ais002,3,4,5``` and two subbands to each of ```ais006,7```. The configuration can be changed to record more (or less) data on a single machine. Note that recording 8 subbands each on two machines can cause significant data loss and should be avoided. Only the ```input``` field of the vissinks need be changed, to send the data stream to a different sink than the specified ```ais``` machines.
