## General description
The Onefeel project started as a student project. The aim was to integrate Feel++ applications and Gmsh through an interface named OneLab.
OneLab allows a Feel++ application to act as black box with inputs and outputs. The inputs are the configuration parameters of the application, which is made of the application-specific and the Feel++ parameters. The output is a msh file.
This project works in two steps:
* First, the application is called with the `--generate-ol` option, that generates the necessary Onelab configuration files;
* Then Gmsh is launched with the set of options previously defined by Onelab.

Example of resulting interface:
![Onefeel example](https://drive.google.com/file/d/0B_O9zQtVIBI6bXNENDN3ajhmYnM/edit?usp=sharing)

## How to use it
The project consists in one script located in `<feelpp_repository_root>/scripts/onelab/` and named `onefeel.sh`. The launching syntax is the following, considering that you are in the `<feelpp_repository_root>/scripts/onelab` directory:
```./onefeel.sh <application_executable> [application_option]```

The optional [application_option] flags allows the user to specify custom option values for the application. This allows to override the default values specified in Feel++ and the application options.

Furthermore, subsequent execution of an application will read back the previously written Onelab configuration file, so configuration values are kept from an execution to an other, unless overriden by options specified on the command line. To return to the default Feel++ values, you can delete the files named `applicationname.ol`, `applicationname.ol.save`, `applicationname.onelab.cfg.ol` and `applicationname.onelab.cfg`.

## Known issues
- The parallel MPI version of an application cannot be used with Onefeel, the code isn't functional yet for it;
- Only a local application can be executed;
- Pay attention to the fact that the file used as input for the Feel++ application is the file specified in the `gmsh.filename` option. If you create a geo file in the interface of Gmsh, don't forget to save it and specify it in the options;
- The output file read by Gmsh must be named `applicationname-1_0.msh`, where application name is generally the last component of the executable name, e.g. in the case of feelpp_doc_myfunctionspace, the application name is myfunctionspace.