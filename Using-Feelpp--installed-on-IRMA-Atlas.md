## Feel++ on IRMA Atlas

**OUTDATED**
Please use [this](https://github.com/feelpp/feelpp/wiki/Irma-Atlas-Cluster) one.

### connect to Atlas

```
ssh irma-atlas.u-strasbg.fr -l <your login>
module load latest.feelpp.profile
```

### build tutorial
```
# if the /ssd/<votre login> directory does not exist
mkdir /ssd/<my login>/
cd /ssd/<my login>/
mkdir feelpp-tutorial
cd feelpp-tutorial
# build the tutorial
cmake -DCMAKE_CXX_COMPILER=/usr/bin/clang++-3.7 -DCMAKE_BUILD_TYPE=Release /usr/share/doc/feel++-doc/examples/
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
set(CMAKE_MODULE_PATH "/usr/share/feel/cmake/modules/")
Find_Package(Feel++)
feelpp_add_application( loadmesh SRCS loadmesh.cpp INCLUDE_IN_ALL)
```
Then configure your Feel++ application using this command
```
cmake .
```
Note that `.` indicates that `CMakeLists.txt`  is in the current directory.

The file `loadmesh.cpp` is a C++ file that will allow to load a mesh 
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
