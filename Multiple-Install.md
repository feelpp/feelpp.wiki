Here a script to quickly compile all the version you can: it find the differents gcc-4* installation and the clang one. Is generates the debug, release and RelWithDebInfo compilation directory.

```bash
#!/bin/bash

# $1 - type
# $2 - C_COMPILER
# $3 - CXX_COMPILER
# $4 - source dir
# $5 - compiler name
# $6 - compiler version

function genere_build {
cd $HOME/installs
mkdir $5-$6_$1
cd $5-$6_$1
cmake $4 -DCMAKE_C_COMPILER=$2 -DCMAKE_CXX_COMPILER=$3 -DCMAKE_BUILD_TYPE=$1
}

cd $HOME
FEELPP_SOURCE=/media/sf_feelpp
_gcc=`which gcc`
_all=`ls -lah $_gcc-4*|sed "s/-/ /g"|awk '{print $12}'`
echo $_gcc
echo $_all
for i in `echo $_all`;
do
  genere_build RelWithDebInfo $_gcc-$i $(echo $_gcc|sed "s/gcc/g++/g")-$i $FEELPP_SOURCE gcc $i
  genere_build release $_gcc-$i $(echo $_gcc|sed "s/gcc/g++/g")-$i $FEELPP_SOURCE gcc $i
  genere_build debug $_gcc-$i $(echo $_gcc|sed "s/gcc/g++/g")-$i $FEELPP_SOURCE gcc $i
done;

  genere_build RelWithDebInfo `which clang` `which clang++` $FEELPP_SOURCE clang `clang --version | grep version | awk '{print $4}'`
  genere_build release `which clang` `which clang++` $FEELPP_SOURCE clang `clang --version | grep version | awk '{print $4}'`
  genere_build debug `which clang` `which clang++` $FEELPP_SOURCE clang `clang --version | grep version | awk '{print $4}'`
```