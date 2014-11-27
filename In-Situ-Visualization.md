# Paraview
## Requirements   
* Paraview >= 4.2, with the development headers, MPI and Catalyst support enabled
* Feel++, built with the following options: `-DFEELPP_ENABLE_VTK_EXPORTER=ON -DFEELPP_ENABLE_VTK_INSITU=ON`

## Usage
### Paraview and simulation running on the same computer:

First, you need to prepare the execution in Paraview:
* Launch Paraview
* Enable Catalyst: Catalyst -> Connect
* Pause the simulation before launching it (Catalyst -> Pause Simulation). It is STRONGLY recommended to stop the execution of the simulation at the first, notably in order to setup the Paraview pipeline you want. Otherwise, the simulation might end before you set the pipeline and thus you won't be able to visualize any data.

Then you can launch the simulation and it will be automatically linked to Paraview.   
Eventually, you can click on the small round icon near the `PVTrivialProducer1` that will appear in the pipeline browser of Paraview to extract the raw data sent from the simulation. It will appear as a new filter named `Extract: PVTrivialProducer1`, which contains your raw data and allows to visualize them.