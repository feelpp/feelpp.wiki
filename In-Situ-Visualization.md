# Paraview
## Requirements   
* Paraview >= 4.2, with the development headers, Python, MPI and Catalyst support enabled:
  * `-DPARAVIEW_USE_MPI=ON -DPARAVIEW_ENABLE_PYTHON=ON -DPARAVIEW_ENABLE_CATALYST=ON -DPARAVIEW_INSTALL_DEVELOPMENT_FILES=ON`
* Feel++, built with the following options: 
  * `-DFEELPP_ENABLE_VTK_EXPORTER=ON -DFEELPP_ENABLE_VTK_INSITU=ON`

## Usage
### Paraview and simulation running on the same computer:

First, you need to prepare the execution in Paraview:
* Launch Paraview;
* Enable Catalyst: Catalyst -> Connect;
* Pause the simulation before launching it (Catalyst -> Pause Simulation). It is STRONGLY recommended to stop the execution of the simulation before launching it, notably in order to setup the Paraview pipeline you want. Otherwise, the simulation might end before you set the pipeline and thus you won't be able to visualize any data.

Then you can launch the simulation by adding the following options:
* `--exporter.format vtk`: Enable VTK exporter (required);
* `--exporter.vtk.insitu.enable 1`: Enable In Situ Visualization;
* `--exporter.vtk.insitu.pyscript insitu.py`: Specify the python script that will be used to describe the Paraview pipeline. 
  
The link with Paraview will be automatically established.   
    
Eventually, you can click on the small round icon near the `PVTrivialProducer1` that will appear in the pipeline browser of Paraview to extract the raw data sent from the simulation. It will appear as a new filter named `Extract: PVTrivialProducer1`, which contains your raw data and allows you to visualize them.

### Paraview running on your local computer and simulation running on a distant computer:

The process is similar to the previous item and uses `pvserver` to serve data on the remote host.

First, we will launch `pvserver` on the remote host. If you want to benefit from remote rendering (i.e. the images will be generated on the remote host), you have to set the DISPLAY variable correctly before launching `pvserver`.   
Launch `pvserver` and it will output a text similar to the following:   
```
Waiting for client...
Connection URL: cs://irma-atlas:11111
Accepting connection(s): irma-atlas:11111
```

Then, launch and prepare Paraview on your local computer:
* Launch Paraview;
* Connect to the remote `pvserver` using the address provided in pvserver output;
* Enable Catalyst: Catalyst -> Connect;
* Pause the simulation before launching it (Catalyst -> Pause Simulation). It is STRONGLY recommended as explained before.

Finally, launch the simulation using the parameters explained in the previous item.