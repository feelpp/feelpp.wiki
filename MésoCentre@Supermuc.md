## Environment to use (save it in ~/.bashrc) :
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
```

## Run cmake with Feel++
```
cmake -DCMAKE_BUILD_TYPE=Release \
    -DFEELPP_ENABLE_MANUAL=OFF \
    -DFEELPP_ENABLE_BENCHMARKS=ON \
    -DFEELPP_ENABLE_OPENGL=OFF \
    -DBLAS_blas_LIBRARY=$packagesBaseDir/blas/BLAS-gcc$gccVersion/blas_LINUX.a \
    -DGFORTRAN_LIBRARY=/lrz/sys/compilers/gcc/$gccVersion/lib64/libgfortran.so \
    /home/..../github/feelpp/
```

## Example of Loadleveler script
```
#@ shell = /usr/bin/ksh
#@ job_type = MPICH
#@ environment = COPY_ALL
#@ island_count=1
#@ job_name = brainbloodflow
#@ class = test
#@ node_usage = not_shared
#@ wall_clock_limit = 00:40:00
#@ network.mpi = sn_all,,us,,
#@ notification = never
#@ initialdir = $(home)/mydir
#@ output = brainbloodflow.$(jobid).out
#@ error =  brainbloodflow.$(jobid).err
#@ node = 32
#@ total_tasks = 512
#@ queue
mpirun --bind-to-core /home/hpc/pr89me/pr3da299/myworkdir/feelpp.build-release-gcc46/research/fsi/applications/fluid/brainbloodflow/brainbloodflow_P2P1Geo1 \
       --config-file=/home/hpc/pr89me/pr3da299/github/feelpp/research/fsi/applications/fluid/brainbloodflow/brainbloodflow.cfg --fluid.verbose=true -mat_mumps_icntl_24 1
```
more details : http://www.lrz.de/services/compute/supermuc/loadleveler/

## CPU time budget and file system quotas 
```
budget_and_quota 
```