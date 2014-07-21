## Git

Use the bare method described in the [PRACE supercomputer tutorial](https://github.com/feelpp/feelpp/wiki/Git)

## Base modules for compiling Feel++

A basic working configuration for modules to put in your the rc file of your shell on Curie@TGCC:   
(Might need some update if the page becomes old)

```
module load automake/1.14
module load autoconf/2.69
module load cmake/2.8.9
module load boost/1.55_gnu
module load petsc/3.4.3
module load gmsh/2.8.4
module load vtk/6.1.0
```