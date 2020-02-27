This is the original ASKAP imager. The purpose of this software is to perform imaging in a parallel/distributed environment or on a single computer system. The software leverages MPI, however can be run on a simple laptop or a large supercomputer.

# Running the program

It can be run with the following command, where “config.in” is a file containing the configuration parameters described in the next section.
```
$ <MPI wrapper> cimager -c config.in
```

# Parallel/Distributed Execution

The program is distributed and used a master/worker pattern to distribute and manage work. The program requires at least two processes to execute, and failure to either execute cimager as an MPI process or specifying only one MPI process will result in an error.

On the Cray XC30 platform executing with the MPI wrapper takes the form:
```
$ aprun -n 305 -N 20 cimager -c config.in
```
The -n and -N parameters to the aprun application launcher specify 305 MPI processes will be used (304 workers and one master) and each node will host 20 MPI processes. This job then requires 16 compute nodes.

The cimager has no implicit parallelism, rather the configuration parameters allow the user to specify what subset of the total task each worker will carry out.

Example 1: Suppose you have a single measurement set with 304 spectral channels, using 304 workers (as described above) the following configuration parameter can be used to restrict each worker to a single spectral channel:
```
Cimager.Channels    = [1, %w]
```
Upon execution, the %w is replaced with the worker ID, a number from 0 to 303 in the case of 304 workers.

Example 2: If rather than having a single measurement set, you had 304 measurement sets each containing a single spectral channel. In this case the measurement sets are named coarse_chan_0.ms through to coarse_chan_303.ms. The following configuration parameter results in each worker process processing a single measurement set:
```
Cimager.dataset     = coarse_chan_%w.ms
```


TODO: Please add the following info:
- What is it?
- What does it do?
- How to use
- Examples