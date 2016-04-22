# Meshgems

** The licence on irma-atlas is outdated**

## General description
Meshgems is a collection of tools for mesh processing: optimizing, cleaning, tetrahedralizing, hexahedralizing and adapting 3D meshes. The licence provides one token of usage per tool, i.e. only one user can use one of the tools at a given time.

You can check the availability of each application using the following command :
`/opt/DISTENE/DLim/scripts/distene.sh status`

The different tools provided by meshgems are all located in the following directory:
`/opt/DISTENE/MeshGems-2.0/Products/bin`
To launch one of them you just have to launch the corresponding `run_*` script.

## In a nutshell
Checking the availability: `/opt/DISTENE/DLim/scripts/distene.sh status`

Optimize meshes: `/opt/DISTENE/MeshGems-2.0/Products/bin/run_mg-surfopt.sh`

Clean meshes: `/opt/DISTENE/MeshGems-2.0/Products/bin/run_mg-cleaner.sh`

Tetrahedralize: `/opt/DISTENE/MeshGems-2.0/Products/bin/run_mg-tetra.sh`

Hexahedralize: `/opt/DISTENE/MeshGems-2.0/Products/bin/run_mg-hexa.sh`

Adapatative mesh generation: `/opt/DISTENE/MeshGems-2.0/Products/bin/run_mg-adapt.sh`
