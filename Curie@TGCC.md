## Git

Use the bare method described in the [PRACE supercomputer tutorial](https://github.com/feelpp/feelpp/wiki/Git)

## Base modules for compiling Feel++

On Curie, you can configure the modules to load when you login by editing the following file: `~/.module/default`. It contains the modules that will be loaded by default on login, and also avoid you to put `module load` commands in the rc file of your shell (which can cause strange behaviours when using scp notably).

The basic configuration of the `~/.module/default` file is (as of 22/07/14):   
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
module load automake/1.14
module load autoconf/2.69
module load cmake/2.8.9
module load boost/1.55_gnu
module load petsc/3.5.2
module load gmsh/2.8.5
module load vtk/6.1.0
module load hdf5/1.8.9_parallel
```