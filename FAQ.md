## Simulations
**If I'm trying to execute the ara-sim binary I get a 'omnetpp.ini' file not found error. What am I doing wrong?**

You have to pass the omnetpp.ini file along the ara-ini file, e.g.

`./ara-sim simulations/omnetpp.ini`

Here the omnetpp.ini file resides in a simulations directory.

**If I'm trying to execute the ara-sim binary I get a 'line 1: line must be in the form key=value' error. What am I doing wrong?**

You have to specify the ned file(s) using the '-n' option. Please note, that you have to give an absolute path, e.g.

`./ara-sim ../simulations/omnetpp.ini -n /path/to/project/dir/simulations/example.ned`

or a relative path, e.g.:

`./src/ara-sim simulations/omnetpp.ini -n simulations/example.ned`

However, '..' does not work as a path specifier.