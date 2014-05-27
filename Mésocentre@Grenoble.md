### Connection 

To connect to froggy you first need on account on [Perseus](https://perseus.ujf-grenoble.fr).
Then you just have to follow the procedure described in [CIMENT documentation](https://ciment.ujf-grenoble.fr/wiki/index.php/Accessing_to_clusters).

Then you can add the follwing lines in your .ssh/config file
```
Host *.ciment
  User yourLoginName
  ProxyCommand ssh yourLoginName@access-rr-ciment.imag.fr "nc -w 60 `basename %h .ciment` %p"
Host froggy
   Hostname froggy.ciment
```

Now you can simply use `ssh -Y froggy` to connect to froggy

## Environment to use (save it in ~/.bashrc)
```
# Source global definitions                                                                                                                                                                                                                   
if [ -f /etc/bashrc ]; then
        . /etc/bashrc
fi

source /applis/site/env.bash
module load bullxde

module load gcc/4.8.2_gcc-4.4.6
export LD_LIBRARY_PATH=/applis/site/stow/gcc_4.4.6/gcc_4.8.2/lib64:$LD_LIBRARY_PATH

module load autoconf/2.69_gcc-4.4.6
module load cloog/0.18.1_gcc-4.4.6
module load cmake/2.8.11.2_gcc-4.4.6
module load eigen/3.2.0_gcc-4.4.6
module load openmpi/1.6.4_gcc-4.4.6
module load bison/2.7.1_gcc-4.4.6
module load flex/2.5.37_gcc-4.4.6
module load intel-mkl/14.0.2

export compilerVersion=_gcc4.8.2
export mpiBuildType=-openmpi

export packagesBuildBaseDir=/home/chabannes/packages.build
export packagesInstallBaseDir=/home/chabannes/packages.install

export petscVersion=3.4.4
export petscName=petsc-3.4.4
export slepcVersion=3.4.4
export slepcName=slepc-3.4.4
export petscFullName=$petscName$compilerVersion-mkl$mpiBuildType
export slepcFullName=$slepcName$compilerVersion$mpiBuildType
export PETSC_DIR=$packagesInstallBaseDir/petsc/$petscFullName
export SLEPC_DIR=$packagesInstallBaseDir/slepc/$slepcFullName

export boostVersion=1_54_0
export boostName=boost-$boostVersion
export boostFullName=$boostName$compilerVersion$mpiBuildType
export BOOST_DIR=$packagesInstallBaseDir/boost/$boostFullName
export BOOSTROOT=$BOOST_DIR

export gmshVersion=2.8.4
export gmshName=gmsh-$gmshVersion
export gmshFullName=$gmshName$compilerVersion
export GMSH_DIR=$packagesInstallBaseDir/gmsh/$gmshFullName

export vtkVersion=6.1.0
export vtkName=VTK-$vtkVersion
export vtkFullName=$vtkName$compilerVersion
export VTK_DIR=$packagesInstallBaseDir/vtk/$vtkFullName

export PATH=$GMSH_DIR/bin:$PATH
export LD_LIBRARY_PATH=$BOOSTROOT/lib:$LD_LIBRARY_PATH
export LD_LIBRARY_PATH=$GMSH_DIR/lib:$LD_LIBRARY_PATH
export LD_LIBRARY_PATH=$VTK_DIR/lib:$LD_LIBRARY_PATH

#  this tells google-glog and feel++ to store the logfile in $WORK/feelpp.logs                                                                                                                                                                
export FEELPP_SCRATCHDIR=$SCRATCH_DIR/mylogin/feelpp.logs
```


## Environment to use (save it in ~/.bashrc) [[DEPRECATED]] :
```
# Source global definitions                                                                                                                                                                                                        
if [ -f /etc/bashrc ]; then
        . /etc/bashrc
fi

# User specific aliases and functions                                                                                                                                                                                              
source /applis/ciment/v2/env.bash

module load binutils/2.21.1_gcc-4.6.2
module load ciment/devel_gcc-4.6.2
module load openmpi/1.4.4_gcc-4.6.2
module load zlib/1.2.7_gcc-4.6.2
module load glib/2.34.2_gcc-4.6.2
module load emacs/23.4_gcc-4.6.2
module load cmake/2.8.8_gcc-4.6.2                                                                                                                                                                                      
module load lapack/3.4.0_gcc-4.6.2
module load boost/1.48.0_gcc-4.6.2
module load python/2.7.3_gcc-4.6.2
module load bison/2.6.5_gcc-4.6.2
module load flex/2.5.35_gcc-4.6.2
module load autoconf/2.69_gcc-4.6.2
module load automake/1.12_gcc-4.6.2

export LD_PRELOAD=/applis/ciment/v2/x86_64/lib/libc.so.6
export PATH=/home/chabannes/packages/git/git-1.8.2-install/bin/:$PATH

export packagesBaseDir=/home/chabannes/packages/
export gccVersion=4.6.2
export gccDir=/applis/ciment/v2/stow/x86_64/gcc_4.6.2/gcc_$gccVersion/

export gmshDir=$packagesBaseDir/gmsh/gmsh-2.7.0.install-gcc$gccVersion
export GMSH_DIR=$gmshDir
export BOOSTROOT=$boost_DIR
export petscDir=$packagesBaseDir/petsc/petsc-3.3-p6-install-gcc$gccVersion
export PETSC_DIR=$petscDir

export PATH=$GMSH_DIR/bin:$PATH
export PATH=$BOOSTROOT/include:$PATH

export LD_LIBRARY_PATH=$GMSH_DIR/lib:$LD_LIBRARY_PATH
export LD_LIBRARY_PATH=$BOOSTROOT/lib:$LD_LIBRARY_PATH

export VTK_DIR=$packagesBaseDir/vtk/VTK5.10.1-install-gcc$gccVersion-staticlib/                                  |
export LD_LIBRARY_PATH=$VTK_DIR/lib/vtk-5.10:$LD_LIBRARY_PATH 

# very important : fix internal compiler error with feel++                                                                                                                                                                         
ulimit -s unlimited

```
## Environment to use OpenTurns (add to ~/.bashrc) :
```
# modules to load
module load R/3.0.0_gcc-4.6.2
module load swig/2.0.9_gcc-4.6.2
module load libxml2/2.9.0_gcc-4.6.2
module load python/2.7.3_gcc-4.6.2

# unload bison 2.6.5 : opentunrs does not build with this version
module unload bison/2.6.5_gcc-4.6.2 

# to get matplotlib (optionnal for OpenTurns but required for sensitivity analysis)
module load libpng/1.5.9_gcc-4.6.2
module load freetype/2.4.9_gcc-4.6.2
module load gtk+/2.24.10_gcc-4.6.2

export R_LIBS_USER=/home/trophime/packages/R/lib
export PYTHONPATH=home/trophime/packages/lib/python2.7/site-packages/:/home/trophime/packages/openturns/lib64/python2.7/site-packages

export LD_LIBRARY_PATH=/home/trophime/packages/openturns/lib:$LD_LIBRARY_PATH
export PATH=/home/trophime/packages/openturns/bin:$HOME/packages/bison/bin:$PATH
```

## Run cmake with Feel++
```
cmake -DCMAKE_BUILD_TYPE=Release -DFEELPP_RESET_ENV_LIBRARY_PATH=OFF /home/.../feelpp
```

## Submit a "passive" job to OAR
```
oarsub -S ./shell_script.sh
```
## Example of a shell_script.sh [NEW]
```
#!/bin/bash                                                                                                                                                                                                                                   
#OAR -l /nodes=8,walltime=24:00:00                                                                                                                                                                                                             
#OAR -p memcore >= 8                                                                                                                                                                                                                          

###OAR -t devel                                                                                                                                                                                                                               
#OAR --project hpcfeelpp                                                                                                                                                                                                                      

#OAR --stdout feelpp.out                                                                                                                                                                                                          
#OAR --stderr feelpp.err                                                                                                                                                                                                          
set -e
. /applis/site/env.bash

 mpirun -np `cat $OAR_FILE_NODES|wc -l` -x LD_LIBRARY_PATH  --prefix $openmpi_DIR --machinefile $OAR_NODE_FILE  -mca orte_rsh_agent "oarsh" \
   myexecutable --config-file=mycfg
```

## Example of a shell_script.sh
```
#!/bin/bash
#OAR -n jobname
#OAR -l /nodes=1,walltime=0:15:00
#OAR --project feelpp-freeride
#OAR --stdout feelpp-freeride.out
#OAR --stderr feelpp-freeride.err

source /applis/ciment/v2/env.bash
module load openmpi/1.4.4_gcc-4.6.2
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/lib64

cd $OAR_WORKDIR
# Number of cores
nbcores=`cat $OAR_NODE_FILE|wc -l`
# Number of nodes
nbnodes=`cat $OAR_NODE_FILE|sort|uniq|wc -l`
#Name of the first node
firstnode=`head -1 $OAR_NODE_FILE`
#Number of cores allocated on the first node (it is the same on all the nodes)
pernode=`grep "$firstnode\$" $OAR_NODE_FILE|wc -l`

cat $OAR_NODE_FILE

# launch the application
mpirun -np $nbcores -x LD_LIBRARY_PATH --prefix $openmpi_DIR --machinefile $OAR_NODE_FILE  \
 -mca plm_rsh_agent "oarsh" \
 /path/to/executable --option1=var1 --option2=var2
```

## Check status of a "passive" job
```
oarstat [-fj] [JOBID]
```

## Delete a job
```
oardel JOBID
```

For more details, see 
* CIMENT docs on [OAR](https://ciment.ujf-grenoble.fr/wiki/index.php/OAR_tutorial) 
* [FROGGY docs](https://ciment.ujf-grenoble.fr/wiki/index.php/Froggy) for more details
Note that you need on account on CIMENT to get access these pages