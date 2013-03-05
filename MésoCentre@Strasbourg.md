Welcome to the "Run From Scratch on MésoCentre" (see http://services-numeriques.unistra.fr/hpc/acces-aux-ressources.html) page for Feel++.

## New login machine: hpc-login

##Environment to use (save it in ~/env.sh):

_module load libs/mkl13_

_module load visu/vtk_

_export gccVersion=4.7.2_ #(4.6.3 also avaible)

_export gccDir=/usr/local/feelpp/gcc-$gccVersion_

_export openmpiDir=/usr/local/feelpp/openmpi/gcc-$gccVersion/_

_export boostDir=/usr/local/feelpp/boost/gcc-$gccVersion/_

_export gmshDir=/usr/local/feelpp/gmsh/gcc-$gccVersion/_

_export petscDir=/usr/local/feelpp/petsc/gcc-$gccVersion/_

_export feelppDir=/usr/local/feelpp/feelppDir/gcc-$gccVersion/_


_export CC=$gccDir/bin/gcc_

_export CXX=$gccDir/bin/g++_

_export FC=$gccDir/bin/gfortran_

_export F90=$gccDir/bin/gfortran_

_export BOOSTROOT=$boostDir_

_export GMSH_DIR=$gmshDir_

_export PETSC_DIR=/usr/local/feelpp/petsc/gcc-$gccVersion_

_export PATH=$gccDir/bin:$PATH_

_export PATH=$openmpiDir/bin:$PATH_

_export PATH=$BOOSTROOT/include:$PATH_

_export PATH=$GMSH_DIR/bin:$PATH_

_export LD_LIBRARY_PATH=$gccDir/lib:$LD_LIBRARY_PATH_

_export LD_LIBRARY_PATH=$gccDir/lib64:$LD_LIBRARY_PATH_

_export LD_LIBRARY_PATH=$openmpiDir/lib:$LD_LIBRARY_PATH_

_export LD_LIBRARY_PATH=$BOOSTROOT/lib:$LD_LIBRARY_PATH_

_export LD_LIBRARY_PATH=$GMSH_DIR/lib:$LD_LIBRARY_PATH_

## The quick disk is on /workdir (17 To free at this time)

## Two kind of job submission: salloc (interative) & sbatch

### Batch example:
Save it in myBatch.slurm

_#! /bin/bash_

_#SBATCH -n 2048 #need 2048 cores (one thread by core)_

_source $HOME/.bashrc #or source ~/myEnv_

_export IMPORTANT_VAR=important_value_

_cd /workdir/math/`whoami`_

_mpirun --bind-to-core -x LD_LIBRARY_PATH  -x IMPORTANT_VAR /where/is/my/app --option1=arg1 --option2=arg2_

To execute, just type:
sbatch myBatch.slurm

## Visualisation process

### rsync the workidir on your computer

### export view using ssh -Y

### use Chicken of the Vnc:
1. log in hpc-visu
2. launch the server: /opt/TurboVNC/bin/vncserver
Enter a password (you choose one)
see:
_New 'X' desktop is hpc-visu-01:6_
3. With chicken on the VNC, log into hpc-visu, display 6 (on that example) and use your password to connect.
4. open a term in the display opened, launch:
_vglrun xterm -ls -sb_
To let the process launched by xterm working on a gpu.
5. lauch paraview & enjoy.