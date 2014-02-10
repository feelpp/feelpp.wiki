# Feel++ on LRZ/SuperMUC

##### Table of Contents
[Shell Environment](#shell)  
[CMake](#cmake)  
[Job Submission](#ll)  
[Budget and Quota](#budget)  

## Environment to use with gcc47 (save it in ~/.bashrc) :
```
. /etc/profile
. /etc/profile.d/modules.sh
module load prace
module unload fortran/intel/13.1
module unload ccomp/intel/13.1
module unload poe/1.3
module unload mpi.ibm/1.3
module unload mkl/11.0
module unload netcdf/4.2
module unload scalapack/mkl

module load gcc/4.7
module load mkl/11.1_gcc
module load git

# mpi variants : [-mpi.ibm.1.3_gcc,-mpi.intel.4.1_gcc,-mpi.ompi.1.6_gcc, -ompiRebuild]
export mpiBuildType=-ompiRebuild

if [ $mpiBuildType == -mpi.ibm.1.3_gcc ]
then
    #echo "load mpi.ibm.1.3_gcc"
    module load poe/1.3
    module load mpi.ibm/1.3_gcc
elif [ $mpiBuildType == -mpi.intel.4.1_gcc ]
then
    #echo "load mpi.intel/4.1_gcc"
    module load mpi.intel/4.1_gcc
elif [ $mpiBuildType == -mpi.ompi.1.6_gcc ]
then
    #echo "load mpi.ompi/1.6/gcc"
    module load mpi.ompi/1.6/gcc
elif [ $mpiBuildType == -ompiRebuild ]
then
    #echo "load ompiRebuild"
fi

export packagesBaseDir=/gpfs/work/pr89me/pr3da299/build.packages/
export gccVersion=4.7.2
export gccDir=/lrz/sys/compilers/gcc/$gccVersion/

export CC=$gccDir/bin/gcc
export CXX=$gccDir/bin/g++
export FC=$gccDir/bin/gfortran
export F90=$gccDir/bin/gfortran

export PATH=$packagesBaseDir/cmake/cmake-2.8.10.2-install/bin:$PATH
export LD_LIBRARY_PATH=$packagesBaseDir/blas/BLAS-gcc$gccVersion:$LD_LIBRARY_PATH
export LD_LIBRARY_PATH=$packagesBaseDir/cblas/CBLAS-gcc$gccVersion/lib:$LD_LIBRARY_PATH
export LD_LIBRARY_PATH=$packagesBaseDir/lapack/lapack-3.4.2.install-gcc$gccVersion/lib:$LD_LIBRARY_PATH

export BOOSTROOT=$packagesBaseDir/boost/boost_1_54_0-install-gcc$gccVersion$mpiBuildType
export VTK_DIR=$packagesBaseDir/vtk/VTK5.10.1-install-gcc$gccVersion$mpiBuildType-staticlib
export GMSH_DIR=$packagesBaseDir/gmsh/gmsh-2.8.2.install-gcc$gccVersion$mpiBuildType
export PETSC_DIR=$packagesBaseDir/petsc/petsc-3.4.2-install-gcc$gccVersion$mpiBuildType-mkl-parmetis
export SLEPC_DIR=$packagesBaseDir/slepc/slepc-3.4.1-install-gcc$gccVersion$mpiBuildType

export PATH=$GMSH_DIR/bin:$PATH

if [ $mpiBuildType == -ompiRebuild ]
then
    export openmpiDir=$packagesBaseDir/openmpi/openmpi-1.6.3-install-gcc-$gccVersion/
    export PATH=$openmpiDir/bin:$PATH
    export LD_LIBRARY_PATH=$openmpiDir/lib:$LD_LIBRARY_PATH
fi

export LD_LIBRARY_PATH=$BOOSTROOT/lib:$LD_LIBRARY_PATH
export LD_LIBRARY_PATH=$GMSH_DIR/lib:$LD_LIBRARY_PATH
export LD_LIBRARY_PATH=$VTK_DIR/lib/vtk-5.10:$LD_LIBRARY_PATH

#  this tells google-glog and feel++ to store the logfile in $WORK/feelpp.logs
export FEELPP_SCRATCHDIR=$WORK/feelpp.logs
```


<a name="shell"/>
## Environment to use with gcc46 (save it in ~/.bashrc) :
```
module load prace
module unload fortran/intel/12.1
module unload ccomp/intel/12.1
module unload mpi.ibm/1.2
module unload mkl/11.0
module load gcc/4.6
module load git

export packagesBaseDir=/gpfs/work/pr89me/pr3da299/build.packages/
export gccVersion=4.6.1
export openmpiDir=$packagesBaseDir/openmpi/openmpi-1.6.3-install-gcc-$gccVersion/
export boostDir=$packagesBaseDir/boost/boost_1_49_0-install-gcc$gccVersion/
export gmshDir=$packagesBaseDir/gmsh/gmsh-2.7.0.install-gcc$gccVersion
export petscDir=$packagesBaseDir/petsc/petsc-3.3-p6-install-gcc$gccVersion-mkl/
export vtkDir=$packagesBaseDir/vtk/VTK5.10.1-install-gcc$gccVersion-staticlib/

export gccDir=/lrz/sys/compilers/gcc/$gccVersion/
export CC=$gccDir/bin/gcc
export CXX=$gccDir/bin/g++
export FC=$gccDir/bin/gfortran
export F90=$gccDir/bin/gfortran
export BOOSTROOT=$boostDir
export GMSH_DIR=$gmshDir
export PETSC_DIR=$petscDir
export VTK_DIR=$vtkDir

export PATH=$openmpiDir/bin:$PATH
export PATH=$BOOSTROOT/include:$PATH
export PATH=$GMSH_DIR/bin:$PATH
export PATH=$packagesBaseDir/cmake/cmake-2.8.10.2-install/bin:$PATH

export LD_LIBRARY_PATH=$openmpiDir/lib:$LD_LIBRARY_PATH
export LD_LIBRARY_PATH=$packagesBaseDir/blas/BLAS-gcc$gccVersion:$LD_LIBRARY_PATH
export LD_LIBRARY_PATH=$packagesBaseDir/cblas/CBLAS-gcc$gccVersion/lib:$LD_LIBRARY_PATH
export LD_LIBRARY_PATH=$packagesBaseDir/lapack/lapack-3.4.2.install-gcc$gccVersion/lib:$LD_LIBRARY_PATH

#export LD_LIBRARY_PATH=/lrz/sys/intel/mkl110u1/lib/em64t:$LD_LIBRARY_PATH
export LD_LIBRARY_PATH=$BOOSTROOT/lib:$LD_LIBRARY_PATH
export LD_LIBRARY_PATH=$GMSH_DIR/lib:$LD_LIBRARY_PATH
export LD_LIBRARY_PATH=$VTK_DIR/lib/vtk-5.10:$LD_LIBRARY_PATH

#  this tells google-glog and feel++ to store the logfile in $WORK/feelpp.logs
export FEELPP_SCRATCHDIR=$WORK/feelpp.logs
```
### Using clang 3.3

If you ever wish to compile Feel++ with clang you could simply add the following lines to your  ~/.bashrc.
Note that you also have access to lldb the clang debugger.

```
if [ -z $CLANG_DIR ] ; then
   export CLANG_DIR=/gpfs/work/pr89me/pr3de299/build.packages/clang
   export clangVersion=3.3
   
   if [ ! -d $CLANG_DIR/clang-$clangVersion ]; then
      echo $CLANG_DIR/clang-$clangVersion "do not exist"
      echo "Please check"
      exit 1
   fi
   
   export LD_LIBRARY_PATH=$CLANG_DIR/clang-$clangVersion/lib:$LD_LIBRARY_PATH
   export PATH=$CLANG_DIR/clang-$clangVersion/bin:$PATH
fi
```

<a name="cmake"/>
## Run cmake with Feel++

Feel++/CMake detects automatically LRZ/Supermuc configuration and sets the proper CMake variables.
You can still tune cmake by hand of course.

```
cmake -DCMAKE_BUILD_TYPE=Release <path-to-feel++-to-toplevel-cmakelist>
```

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

more details : http://www.lrz.de/services/compute/supermuc/loadleveler/

<a name="budget"/>

## $HOME and $WORK directories

You have to be carefull with the directory you are in when running the code, and particularly
in which directory are the results files stored.
Especially, $HOME and $WORK don't use the same filesystem. 
$HOME uses a NFS filesystem, which is very low and not adapted to manipulate a large number of files in a parallel context. $WORK uses a GPFS filesystem which is much more efficient.

We would advise you to check that the results file (and all the files needed at run time) are stored into $WORK directory, instead of $HOME (even this should be done automatically, during the loading of Feel++ environment).

## CPU time budget and file system quotas
```
budget_and_quota
```