## Installation
**If I try to compile the code I receive the '/bin/sh: 1: opp_makemake: not found; make[1]:  *** [makefiles] Error 127' error. What does it mean?**

It is most likely that you either haven't installed OMNeT++ or the 'opp_makemake' command is not in your path. You should check the PATH variable of your shell environment.

## Development

## Simulations
**How do I run a simulation?**

We provide a shell script in the simulation directory you can execute it from the root of the project directory , e.g.

`./simulations/run.sh`

**How do I debug a simulation?**

We provide a shell script which uses nemiver as a debug frontend, you can call it from the simulations directory, e.g.

`./nemiver.sh`

**How do I add my own simulation scenario?**

You should add your NED file to the simulations/ directory and add the required parameter settings in the omnetpp.ini file which resides also in the simulations/ directory. The already existing NED files for different scenarios, e.g. 'manetTest.ned' might be a good starting point how such a simulation scenario could look alike.