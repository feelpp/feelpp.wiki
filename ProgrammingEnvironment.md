#summary Programming environment for Feel++
#labels Featured
<wiki:toc max_depth="3" />

= Introduction =

Feel++ relies on several tools to build itself:
 * A building tool : [http://www.cmake.org Cmake] to generate makefiles
 * A compiler:
   * [http://www.gnu.org Gcc] version >= 4.5
   * [http://clang.llvm.org/ Clang] version >= 3.1
   * [http://software.intel.com/en-us/articles/intel-composer-xe/Intel C++]  version >= 12.1
 * PETSc for the solvers
 * GMSH for mesh generation and post-processing/visualisation
 * Paraview for post-processing/visualisation

= Compiling Feel++ =

here is an example on how to build Feel++ using cmake. Note that in-source builds are forbidden(it won't work actually):
{{{
cd <feel_source_dir>
mkdir ../buildir
cd builddir
cmake ../feel
make
}}}

Note that by default `CMAKE_BUILD_TYPE` is set to `Release`.

== Building Feel++ for parallel computations ==

In order to run Feel++ application in parallel, you should first make sure that
you compiled Feel++ with the cmake option `FEELPP_ENABLE_MPI_MODE` set to `ON`.


== Running Feel++ applications in parallel ==

Compile applications in `doc/manual/tutorial`, the general command line read as follows:
{{{
mpirun -np <nb processors> ./feel_doc_<name of the application> <options of the application> <petsc  command line options>
}}}

=== Laplacian in parallel ===

You can run the laplacian example in parallel using the following command
{{{
mpirun -np 8 ./feel_doc_laplacian --hsize=0.01
}}}

== Environment variables affecting cmake ==

If you have to deal with a non-standard installation (e.g. you have to install some software by hand)
you may have to consider the following environment variable that will help `cmake` find the program or library.

 * PETSc
   * *`PETSC_DIR`*: PETSc root directory
   * *`PETSC_ARCH`*: PETSc architecture
 * ANN : Approximate Nearest Neighbor
   * *`ANN_DIR`*: ANN root directory, $ANN_DIR/include contains the headers, $ANN_DIR/lib contains the library
 * GLPK : GNU Linear Programming toolKit
   * *`GLPK_DIR`*: GLPK root directory, $GLPK_DIR/include contains the headers, $GLPK_DIR/lib contains the library
 * GMSH: mesh generator
   * *`GMSH_DIR`*:  GMSH root directory, $GMSH_DIR/include/gmsh contains the headers, $GMSH_DIR/lib contains the library
 * BOOST: C++ Boost Libraries
   * *`BOOSTROOT`*: set the Boost root directory such that $BOOSTROOT/include/ contains the headers, $BOOSTROOT/lib contains the library
   * *`BOOST_INCLUDEDIR`*: set the Boost include directory
   * *`BOOST_LIBRARYDIR`*: set the Boost library directory

=== LD_LIBRARY_PATH ===

If you have indeed an environment with by-hand installed software, you
may have to set `LD_LIBRARY_PATH` so that it points to the list of
directories containing libraries

=== Example: Configuration  ===

On the machine  `irma-hpc`, I had to install lots of software by hand in a centralized place `/usr/local/dev`
here is the content of `.bashrc`

{{{
export PETSC_DIR=/usr/local/dev/lib/petsc
export PETSC_ARCH=linux-gnu-c-debug

export ANN_DIR=/usr/local/dev/
export GMSH_DIR=/usr/local/dev/
export GLPK_DIR=/usr/local/dev/

export BOOSTROOT=/usr/local/dev
export BOOST_INCLUDEDIR=/usr/local/dev/include
export BOOST_LIBRARYDIR=/usr/local/dev/lib

export LD_LIBRARY_PATH=/usr/local/dev/lib:/usr/local/dev/lib64:$LD_LIBRARY_PATH
}}}

*Note:* `irma-hpc` has now a Debian unstable system and this configuration is no longer necessary on this machine.


= Runtime environment =

== Logging ==

Feel++ generates logfiles when executing applications. There are as many logfiles as they are processes launched, for example
{{{
mpirun -np 10 feelpp_doc_laplacian
}}}

generate 10 logfiles (one per MPI process). A symlink
`feelpp_doc_laplacian.INFO` to one of the processes is created
automatically.

The logging system uses [http://code.google.com/p/google-glog/ google-glog]. Logfiles are stored in
{{{
/tmp/<your login>/feelpp/<executable name:argv[0]>
}}}
For example, if the username is `alfred` and the application is `feelpp_doc_laplacian`, the logfile are stored in
{{{
/tmp/alfred/feelpp/feelpp_doc_laplacian/
}}}

The root directory, by default `/tmp`, is controlled by
`FEELPP_SCRATCHDIR` and `SCRATCHDIR`, the former has precedence over
the latter. This is useful for supercomputers where we have often
`SCRATCHDIR` defined (e.g. on the [http://www-hpc.cea.fr/en/complexe/tgcc.htm TGCC]) in order to store
temporary files such logfiles.

== PETSc ==

* `pc-type`
