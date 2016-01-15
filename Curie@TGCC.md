## Git

Use the bare method described in the [PRACE supercomputer tutorial](https://github.com/feelpp/feelpp/wiki/Git)

## Info, Queues and Quotas

You can access curie documentation with:
```
curie.info
```

To know which queues are available on curie, you can use the following command:
```
ccc_mqinfo
```

If you want to get information about your current usage of disk space on curie, you can use the following command:
```
ccc_quota
```

## Base modules for compiling Feel++

On Curie, you can configure the modules to load when you login by editing the following file: `~/.module/default`. It contains the modules that will be loaded by default on login, and also avoid you to put `module load` commands in the rc file of your shell (which can cause strange behaviours when using scp notably).


The basic configuration of the `~/.module/default` file is (as of 15/10/15):   
```
module use /opt/Modules/default/modulefiles/applications
module use /opt/Modules/default/modulefiles/environment
module use /opt/Modules/default/modulefiles/tools
module use /opt/Modules/default/modulefiles/graphics
module use /opt/Modules/default/modulefiles/parallel
module use /opt/Modules/default/modulefiles/libraries
module use /opt/Modules/default/modulefiles/compilers
module load ccc
module load dfldatadir
module load intel
module load bullxmpi
```   
You will need to add the following modules to compile Feel++:
```
module load gnu/4.9.1
module load python/2.7.3
module load cmake/3.2.2
module load ann/1.1.2
module load glpk/4.47
module load boost/1.55_gnu
module load gmsh/2.8.5
module load vtk/6.1.0
module load hdf5/1.8.9_parallel
module load cln/1.3.2
```
# Run cmake for build feel++

## Compiling with Curie modules

Use those additional modules:
```
module load petsc/3.6.1_gnu
module load slepc/3.6.1_gnu
module load llvm/3.7.0
```

Use the following CMake command:
```
cmake <path_to_sources>
-DCMAKE_CXX_COMPILER=`which clang++`
-DCMAKE_C_COMPILER=`which clang`
-DCMAKE_BUILD_TYPE=Release
-DFEELPP_ENABLE_PARALUTION=OFF
-DCMAKE_EXE_LINKER_FLAGS_RELEASE="-Wl,--no-as-needed,-lgomp"
```

## Using custom build packages from Feel++ team

### You have an access to ```/ccc/work/cont003/gen7335/chabanv/```
```
export FEELPP_EXTRA_PACKAGES_DIR=/ccc/work/cont003/gen7335/chabanv/packages-install
export CLN_DIR=$CLN_ROOT
export MUMPS_DIR=/usr/local/petsc-3.5.2/
export PETSC_DIR=$FEELPP_EXTRA_PACKAGES_DIR/petsc-3.6.2/
export SLEPC_DIR=$FEELPP_EXTRA_PACKAGES_DIR/slepc-3.6.1/ 
export LLVM_DIR=$FEELPP_EXTRA_PACKAGES_DIR/llvm-3.7.0/
cmake \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_C_COMPILER=$LLVM_DIR/bin/clang \
    -DCMAKE_CXX_COMPILER=$LLVM_DIR/bin/clang++ \
    <path_of_feelpp_src>
```
### You don't have an access
It's necessary to rebuild yourself clang (based on libstdc++ of gcc-4.9), petsc and maybe slepc.
The configuration used in previous part (with access) for compile clang-3.7, petsc-3.6.2, slepc-3.6.1 is given in ```feelpp/ports/curie/```.

# Use a node for compilation

If you want to build Feel++ on curie, it is advised to use a compute node for compilation.
To do so, you can use the following command:
```
ccc_mprun -T 2000 -p standard -x -s
```
This will request a node exclusively (`-x`) in the standard partition (`-p standard`) in an interactive way (`-s`) and for 2000 secondes (`-T 2000`).
Then you just have to type:
```
make -j 16
```
If the node has 16 cores. 
To get the number of physical cores, use `hwloc-ls`:
```
hwloc-ls | grep Core | wc -l
```
You can also get the number of logical cores (hyperthreading) with:
```
hwloc-ls | grep PU | wc -l
```
Regarding to the number of cores you should use, prefer the first solution with physical cores.