## Feel++ on IRMA Atlas

### connect to Atlas

```
ssh irma-atlas.u-strasbg.fr -l <your login>
# once log in atlas
# go to distribution unstable
schroot -c unstable
```

### build tutorial
```
# set FEELPP_DIR to the directory where feel++ is installed
export FEELPP_DIR=/ssd/feelpp
export PATH=/ssd/feelpp/bin/:$PATH
export LD_LIBRARY_PATH=$FEELPP_DIR/lib:$LD_LIBRARY_PATH

# copy the last 3 lines in the file $HOME/.bashrc

# if the /ssd/<votre login> directory does not exist
mkdir /ssd/<my login>/
cd /ssd/<my login>/
mkdir feelpp-tutorial
cd feelpp-tutorial
# build the tutorial
cmake -DCMAKE_CXX_COMPILER=/usr/bin/clang++ -DCMAKE_BUILD_TYPE=Release /ssd/feelpp/share/doc/feel/examples/
make -j10
```

#### run applications

```
./feelpp_doc_myintegrals
```

#### Retrieve data from atlas

```
mkdir feel
cd feel
# to retreive the data from account atlas_mspreng associated to application
# mymesh
rsync -avz atlas_mpreng@irma-atlas.u-strasbg.fr:/home/atlas_home/atlas_mspreng/feel/mymesh ./
```
### build your own application myapp

create file CMakeLists.txt with the following content. 
```
cmake_minimum_required(VERSION 2.8)
set(CMAKE_MODULE_PATH "$ENV{FEELPP_DIR}/share/feel/cmake/modules/")
Find_Package(Feel++)
feelpp_add_application( loadmesh SRCS loadmesh.cpp INCLUDE_IN_ALL)
```

The file loadmesh.cpp is a C++ file that will allow to load a mesh 
```
#include <feel/feel.hpp>                                                                                                                                                          
                                                                                                                                                                                  
int main( int argc, char** argv )                                                                                                                                                 
{                                                                                                                                                                                 
    using namespace Feel;                                                                                                                                                         
    Environment env( _argc=argc, _argv=argv,                                                                                                                                      
                     _desc=feel_options(),                                                                                                                                        
                     _about=about(_name="loadmesh",                                                                                                                               
                                  _author="Christophe Prud'homme",                                                                                                                
                                  _email="christophe.prudhomme@feelpp.org") );                                                                                                    
                                                                                                                                                                                  
    auto mesh = loadMesh( _mesh = new Mesh<Simplex<2>> );                                                                                                                         
                                                                                                                                                                                  
    std::cout << "measure =" << std::endl                                                                                                                                         
              << integrate( elements( mesh ), cst( 1. ) ).evaluate() << "\n";                                                                                                     
    std::cout << "surface =" << std::endl                                                                                                                                         
              << integrate( boundaryfaces( mesh ), cst( 1. ) ).evaluate() << "\n";                                                                                                
                                                                                                                                                                                  
}                                                                                                                                                                                 
                                                                                                                                                                                  
```
