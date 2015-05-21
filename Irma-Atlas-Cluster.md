## Irma atlas cluster

### Node configuration

The configuration has a frontal node, named irma-atlas, and 4 compute nodes.

Frontal node: irma-atlas:
* 64 cores on 4 sockets (AMD Opteron 6386 SE 2.8 Ghz),
* 512 GB of RAM,
* 2.4 TB of storage on SSD, (directory: /ssd)
* 70 TB for data storage (10'000 rpm HDD), (directory: /data)
* NFS mount to access laboratory data, (such as /home)

Compute nodes (x4):
* 24 cores on 2 sockets (Intel Xeon E5-2680 v3 2.50GHz), hyperthreaded
* 256 GB of RAM
* 1 TB scratch dir (/scratch)
* NFS mount to access frontal node data: /ssd and /data
* NFS mount to access laboratory data, (such as /home)

Everything is interconnected with both 10Gb Ethernet cards and 40Gb Infiniband cards.
The workload manager is [slurm](https://computing.llnl.gov/linux/slurm/).

### Modules

The `module` command is installed on the cluster. It allows you to use specific versions of libraries, that are not present in the packaging system. This is done by modifying your environment variables, like `LD_LIBRARY_PATH` or `PATH`.

The directory for custom installation is `/data/software`.

To be able to use module, you first have to source the base config file:
```
source /etc/profile.d/modules.sh
```
This can be done for example in the config file of your shell (e.g. `~/.bashrc` for bash or `~/.zshrc`for zsh).

Here is a sample code that you can put in your `.bashrc` or `.zshrc` to get the module command and all the available modules on atlas:

<!--
export HOSTNAME=`hostname`
if [[ $HOSTNAME =~ "irma-atlas*" ]]; then
-->
```
# source module configuration
FILE_TO_SOURCE=/etc/profile.d/modules.sh
if [[ -f "${FILE_TO_SOURCE}" ]]; then
    source ${FILE_TO_SOURCE}
else
    echo "File to source (${FILE_TO_SOURCE}) does not exist"
fi

# source atlas configuration for modules
PREVPATH=`pwd`
cd /data/software/config/etc
FILE_TO_SOURCE=feelpprc.sh
if [[ -f "${FILE_TO_SOURCE}" ]]; then
    source ${FILE_TO_SOURCE}
else
    echo "File to source (${FILE_TO_SOURCE}) does not exist"
fi
cd ${PREVPATH}
```
<!--
fi
-->

You can then: 
* List the available modules with:
```
module avail
```
* List the currently load modules with:
```
module list
```
* Load a new module:
```
module load <modulename>
```
* Unload a module:
```
module unload <modulename>
```

When using module, there are two kinds of modules available:
* Single modules: Modules that load environment for a specific library
* Profile modules: Meta-modules that load other modules

When using the modules, you really need to pay attention to the modules you load, specifically due to the dependencies that exist between modules (e.g. petsc is compiled for a specific version of OpenMPI, thus will not work with other MPI versions). For this reason, we will only provide support for Profile modules.
In case you encounter problems, please ask the persons in charge, indicated when you log on atlas.

### Switching network configuration

By default, openmpi will use the best network available, i.e. Infiniband on the cluster (see [OpenMPI tcp](http://icl.cs.utk.edu/open-mpi/faq/?category=tcp#tcp-auto-disable))

However, if you want to use TCP, please refer to [tcp params](http://icl.cs.utk.edu/open-mpi/faq/?category=tcp#tcp-params).

If you want to use ethernet instead of infiniband, just add the following option to the mpirun command:
```
mpirun -mca btl tcp,self -np X ...
```

### Slurm configuration

By default and for each slurm job, a directory named `job.<job_id>` will be created on the `/scratch` directory of each node. You can use it to store additional data. For now, this directory is not deleted at the end of the job, but you need to plan a copy of those data in the /data directory.

### Basic slurm script

Here is a basic slurm script to get you started:

```
#!/bin/bash

# Lines with SBATCH starting with ## are comments and starting with # are actual commands for sbatch

#SBATCH -p public
# number of cores
#SBATCH -n 96
# min-max number of nodes
##SBATCH -N 3-6
# max time of exec (will be killed afterwards)
##SBATCH -t 12:00:00
# number of tasks per node
##SBATCH --tasks-per-node 1
# specify execution constraitns
##SBATCH --constraint \"intel\"
# min mem size
##SBATCH --mem=16684
# display info about cpu binding
##SBATCH --cpu_bind=verbose
# send a mail at the end of the exec
#SBATCH --mail-type=END
#SBATCH --mail-user=login@server.com

# If you want to have access to Feel++ logs
# export the FEELPP_SCRATCHDIR variable to an NFS mounted directory
export FEELPP_SCRATCHDIR=/scratch/job.$SLURM_JOB_ID

#################### OPTIONAL: 
# In case you want to use modules.
# You first have to activate the module command
source /etc/profile.d/modules.sh

# Source the configuration for Feel++ or your custom configuration
PREVPATH=`pwd`
cd /data/software/config/etc
source feelpprc.sh
cd ${PREVPATH}

# Load modules here
# This is an example of module to load
module load gcc490.profile
#################### OPTIONAL:

# Finally launch the job
# mpirun of openmpi is natively interfaced with Slurm
# No need to precise the number of processors to use
cd <appdir>
mpirun --bind-to-core -x LD_LIBRARY_PATH <appname> --config-file <appcfg.cfg>

mkdir -p /data/<login>/slurm
cp -r /scratch/job.$SLURM_JOB_ID /data/<login>/slurm
```

See [sbatch](https://computing.llnl.gov/linux/slurm/sbatch.html) for additional commands.