This page provides a rough installation guide for installing OMNeT++ and libara on Linux based systems. It also assumes that you have a fair understanding of the linux command line.

## OMNeT++
Download the latest version of OMNeT++.
```bash
[frey@pandora ~]$ curl -L -O http://www.omnetpp.org/omnetpp/doc_download/2247-omnet-43-source--ide-tgz
```
rename the package
```bash
[frey@pandora ~]$ mv 2247-omnet-43-source--ide-tgz omnet-43-source--ide.tgz
```
and extract the content
```bash
[frey@pandora ~]$ tar xzf omnet-43-source--ide.tgz 
```
and build it
```bash
[frey@pandora ~]$ mv omnetpp-4.3/ ~/Software/.
[frey@pandora ~]$ ./configure ; make
```
If you prefer a headless build, start the configure script with the following option
```bash
[frey@pandora ~]$ NO_TCL=1 ./configure ; make
```

## libara