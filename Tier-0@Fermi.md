# Feel++ on Fermi/Cineca

##### Table of Contents
[Shell Environment](#shell)
[CMake](#cmake)
[Job Submission](#ll)
[Budget and Quota](#budget)


## Document from Cineca

 - http://www.hpc.cineca.it/content/ibm-fermi-user-guide
 - http://www.hpc.cineca.it/content/batch-scheduler-loadleveler-0

<a name="shell"/>
## Shell Environment

First you need to source the Feel++ configuration on Fermi as follows
```
source $WORK/local/config/etc/feelpprc.sh
```
then type
```
module avail
```
to see all the available modules and in particular the Feel++ ones.

Be careful, this supercomputer requires cross-compiling in order to build
executables for the compute nodes. The current feelpp compilers are only for
the front-end nodes. We need to recompile these compilers using the
cross-compiler `bgq-gnu` or `bgq-xl`.

<a name="ll"/>
## Example of Loadleveler script

Feel++/CMake scripts generates automatically LoadLeveler script for each Feel++ application defined using `feelpp_add_application`
the LoadLeveler script have as prefix the application name and as suffix `.ll`.
For example in `quickstart` directory, you will find on SuperMuc `feelpp_qs_laplacian.ll` which will allow you to submit
by default `feelpp_qs_laplacian` on 64 processors.

```
llsubmit feelpp_qs_laplacian.ll
```

The standard output and error files have prefix the name of the application, then the jobib then `out` and `err` respectively.

more details :
 - http://www.hpc.cineca.it/content/batch-scheduler-loadleveler-0

<a name="budget"/>

## $HOME and $WORK directories

You have to be carefull with the directory you are in when running the code, and particularly
in which directory are the results files stored.
Especially, $HOME and $WORK don't use the same filesystem.
$HOME uses a NFS filesystem, which is very low and not adapted to manipulate a large number of files in a parallel context. $WORK uses a GPFS filesystem which is much more efficient.

We would advise you to check that the results file (and all the files needed at run time) are stored into $WORK directory, instead of $HOME (even this should be done automatically, during the loading of Feel++ environment).
