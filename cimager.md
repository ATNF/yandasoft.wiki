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

# Configuration Parameters

Parset parameters understood by imager are given in the following table (all parameters must have Cimager prefix, i.e. Cimager.dataset). For a number of parameters certain keywords are substituted, i.e. %w is replaced by the worker number (rank-1, if there is only one pool of workers) and %n by the number of nodes in the parallel case. In the serial case, these special strings are substituted by 0 and 1, respectively. Similarly, %r is substituted by the rank number rather than the worker number. This may be handy for tasks which do not have a master or if it is more practical to number the files starting from 1. The substitution allows to reuse the same parameter file on all nodes of the cluster if the difference between jobs assigned to individual nodes can be coded by using these keywords (e.g. using specially crafted file names). Note, if there is more than 1 group of workers (e.g. parallel calculation of Taylor terms), %w index spans the workers in one group rather than the global pool of workers. This is done to allow the same file name to be used for corresponding worker in different groups (i.e. all Taylor terms are build from the same file). If a parameter supports substitution, it is clearly stated in the description.

A number of other parameters allowing to narrow down the data selection are understood. They are given in a separate table (see Data Selection) and should also have the Cimager prefix. Note that option Cimager.CorrelationType will be ignored and default to “cross”.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| imagetype | string | “casa” | Type of the image handler (determines the format of the images, both which are written to or read from the disk). Either “fits” or “casa” can be requested. |
| dataset | string or vector<string> | None | Measurement set file name to read from. Usual substitution rules apply if the parameter is a single string. If the parameter is given as a vector of strings all measurement sets given by this vector are effectively concatenated together on-the-fly in the serial case. In the parallel case, the size of the vector is required to be either 1 or the number of nodes - 1, and therefore there is one measurement set per worker node. |
| nworkergroups | int | 1 | Number of worker groups. This option can only be used in the parallel mode. If it is greater than 1, the model parameters are distributed (as evenly as possible) between the given number of groups of workers (e.g. if one calculates a Taylor term expansion of the order of 1 for one image, setting this parameter to 3 will allow parallel computation of the Taylor terms for this image). This is on top of the normal parallelism within the group (the %w index spans from 0 to the number of workers per group - 1). Essentially, this option allows to throw several workers on the same problem if the model allows partitioning.Taylor terms, faceting and multiple images in the model are the typical use cases. |
| datacolumn | string | “DATA” | The name of the data column in the measurement set which will be the source of visibilities.This can be useful to process real telescope data which were passed through casapy at some stage (e.g. to image calibrated data which are stored in the CORRECTED_DATA column). In the measurement set convention, the DATA column which is used by default contains raw uncalibrated data as received directly from the telescope. Calibration tasks in casapy make a copy when calibration is applied creating a new data column. |
| sphfuncforpsf | bool | false | If true, the default spheroidal function gridder is used to compute PSF regardless of the gridder selected for model degridding and residual gridding. This has a potential to produce better behaving PSF by taking out two major factors of position dependence. Note, this doesn’t make the PSF correct or otherwise,it is just a different approximation |
| calibrate | bool | false | If true, calibration of visibilities will be performed before imaging. See Access to calibrator solutions for details on calibration parameters used during this application process.|
| calibrate.scalenoise | bool | false | If true, the noise estimate will be scaled in accordance with the applied calibrator factor to achieve proper weighting. |
| calibrate.allowflag | bool | false | If true, corresponding visibilities are flagged if the inversion of Mueller matrix fails. Otherwise, an exception is thrown should the matrix inversion fail. |
| calibrate.ignorebeam | bool | false | If true, the calibration solution corresponding to beam 0 will be applied to all beams. |
| gainsfile | string | “” | This is an obsolete parameter, which is still supported for backwards compatibility defining the file with antenna gains (a parset format, keywords look like gain.g11.0, where g11 or g22 in the middle correspond to different polarisations and the trailing number is the zero-based antenna number. The default value (empty string) means no gain correction is performed. The gain file format is the same as produced by Ccalibrator. |
| restore | bool | false | If true, the image will be restored (by convolving with the given 2D gaussian). This is an additional step to normal imaging, which, by default, ends with just a model image. The restored image is written into a separate image file (with the .restored suffix). The convolution is done with the restore solver (see also Solvers) which by default reuses the same parameters used to setup the image solver. An additional preconditioning step with alternative parameters can be specified using restore.preconditioner.xxx, which results in a second set of restored files (with the .alt.restored suffix). The only additional parameter of the restore solver is the shape of the gaussian representing clean beam (or flag to determine the shape). It is given by the restore.beam parameter, which must be present if restore is set to True. |
| residuals | bool | true | If true write out the residual image. |
| restore.beam | vector<string> | None | Either a single word fit or a quantity string describing the shape of the clean beam (to convolve the model image with). If quantity is given it must have exactly 3 elements, e.g. [30arcsec, 10arcsec, 40deg]. Otherwise an exception is thrown. This parameter is only used if restore is set to True. If restore.beam=fit, the code will fit a 2D gaussian to the PSF image (first encountered if multiple images are solved for) and use the results of this fit. |
| restore.beam.cutoff | double | 0.05 | Cutoff for the support search prior to beam fitting, as a fraction of the PSF peak. This parameter is only used if restore.beam=fit. The code does fitting on a limited support (to speed things up and to avoid sidelobes influencing the fit). The extent of this support is controlled by this parameter representing the level of the PSF which should be included into support. This value should be above the first sidelobe level for meaningful results. |
| restore.preconditioner.xxx | vector<string> | None | Specify an additional preconditioner to be used when restoring. This will result in an a second set of restored files with the .alt.restored suffix. See preconditioner below. When using multiple restore solvers, one should use the restore.beam=fit option to allow for different beam shapes. |
| restore.equalise | bool | false | If true, the final residual is multiplied by the square root of the truncated normalised weight (i.e. additional weight described by Sault et al. (1996), which gives a flat noise). Note, that the source flux densities are likely to have position-dependent errors if this option is used because not all flux is recovered during the clean process. However, the images look aesthetically pleasing with this option. |
| restore.updateresiduals | bool | true | The residual image written out by the restore solver can be updated using the latest model. This is now the default behviour. Note the majorcycle outputs do not pass through the restore solver so are not updated so therefore correspond to the residuals at the beginning of the last minor cycle. |
| Images.xxx | various | | A number of parameters given in this form define the images one wants to produce (shapes, positions, etc). The details are given in a separate section (see below) |
| nUVWMachines | int32 | number of beams | Size of uvw-machines cache. uvw-machines are used to convert uvw from a given phase centre to a common tangent point. To reduce the cost to set the machine up (calculation of the transformation matrix), a number of these machines is cached. The key to the cache is a pair of two directions: the current phase centre and the tangent centre. If the required pair is within the tolerances of that used to setup one of the machines in the cache, this machine is reused. If none of the cache items matches the least accessed one is replaced by the new machine which is set up with the new pair of directions. The code would work faster if this parameter is set to the number of phase centres encountered during imaging. In non-faceting case, the optimal setting would be the number of synthetic beams times the number of fields. For faceting (btw, the performance gain is quite significant in this case), it should be further multiplied by the number of facets. Direction tolerances are given as a separate parameter. |
| uvwMachineDirTolerance | quantity string | “1e-6rad” | Direction tolerance for the management of the uvw-machine cache (see nUVWMachines for details). The value should be an angular quantity. The default value corresponds roughly to 0.2 arcsec and seems sufficient for all practical applications within the scope of ASKAPsoft. |
| gridder | string | None | Name of the gridder, further parameters are given by gridder.something. See Gridders for details. |
| rankstoringcf | int | 1 | In the parallel mode, only this rank will attempt to export convolution functions if this operation is requested (see tablename option in the Gridders) This option is ignored in the serial mode. |
| visweights | string | “MFS” if any nterms > 1, “” otherwise | If this parameter is set to “MFS” gridders are setup to grid/degrid with the weight required for multi-frequency synthesis. At the moment, this parameter is decoupled from the image setup, which has to be done separately in a consistent way to use MSMFS (nterms should be set to something greater than 1). |
| visweights.MFS.reffreq | double | ave freq (see frequency above) | Reference frequency in Hz for MFS processing (see above). |
| solver | string | None | Name of the solver, further parameters are given by solver.something. See Solvers for details. |
| threshold.xxx | various | | Thresholds for the minor and major cycle (cycle termination criterion), see Solvers for details. |
| preconditioner.xxx | various | | Preconditioners applied to the normal equations before the solver is called, see Solvers for details. |
| ncycles | int32 | 0 | Number of major cycles (and iterations over the dataset). |
| sensitivityimage | bool | true | If true, an image with theoretical sensitivity will be created in addition to weights image. |
| sensitivityimage.cutoff | float | 0.01 | Desired cutoff in the sensitivity image. |
| freqframe | string | topo | Frequency frame to work in (the frame is converted when the dataset is read). Either lsrk or topo is supported. |

TODO: Please add the following info:
- What is it?
- What does it do?
- How to use
- Examples