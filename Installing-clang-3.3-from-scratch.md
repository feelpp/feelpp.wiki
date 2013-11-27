Copied/modified from: http://acuasi.alaska.edu/2013/06/21/compile-and-use-llvm-3-3-on-os-x/

```
svn co http://llvm.org/svn/llvm-project/llvm/tags/RELEASE_33/final llvm33
cd llvm33/tools
svn co http://llvm.org/svn/llvm-project/cfe/tags/RELEASE_33/final clang
cd ../..
mkdir llvm33build
cd llvm33build
../llvm33/configure --enable-optimized --prefix=/usr/local/feelpp/clang-3.3 --enable-shared=yes
make -j5
```
### Installing on SuperMuc

To get clang on Supermuc you can also use the git repository. The procedure is mostly explained
in http://llvm.org/docs/GettingStarted.html#git-mirror. 

First you need to retreive llvm git repositories on a machine A
```
git clone http://llvm.org/git/llvm.git
git clone http://llvm.org/git/clang.git llvm/tools/clang
git clone http://llvm.org/git/lldb.git llvm/tools/lld
git clone http://llvm.org/git/clang-tools-extra.git llvm/tools/clang/tools/extra
git clone http://llvm.org/git/compiler-rt.git llvm/projects/compiler-rt
```
Then you have to use techniques described in https://github.com/feelpp/feelpp/wiki/Git to get llvm git repositories on SuperMuc. Checkout release_33 branch from all git repositories to get clang 3.3

Once the git repositories are create on lrz you can build clang using this script:
```
#!/bin/bash

# Loading prace and develop env
typeset -f module > /dev/null
if [ $? != 0 -a -r /etc/profile.d/modules.sh ] ; then
  . /etc/profile.d/modules.sh
fi

VERSION=3.3

mkdir -p Build-${VERSION}
mkdir -p clang-${VERSION}
export PCRE_DIR=/gpfs/work/pr89me/pr3de299/build.packages/pcre
export LD_LIBRARY_PATH=$PCRE_DIR/lib:$LD_LIBRARY_PATH

export LIBEDIT_DIR=/gpfs/work/pr89me/pr3de299/build.packages/libedit
export LD_LIBRARY_PATH=$LIBEDIT_DIR/lib:$LD_LIBRARY_PATH

export SWIG_DIR=/gpfs/work/pr89me/pr3de299/build.packages/swig
export LD_LIBRARY_PATH=$SWIG_DIR/lib:$LD_LIBRARY_PATH
export PATH=$SWIG_DIR/bin:$PATH

cd Build-${VERSION}
/home/hpc/pr89me/pr3de299/github/llvm/configure \
    --enable-optimized \
    --prefix=${WORK}/build.packages/clang/clang-${VERSION} \
    --enable-shared=yes \
    --with-gcc-toolchain=/lrz/sys/compilers/gcc/$gccVersion \
    --enable-targets="x86_64" \
    CC=/lrz/sys/compilers/gcc/$gccVersion/bin/gcc \
    CXX=/lrz/sys/compilers/gcc/$gccVersion/bin/g++ \
    CPPFLAGS="-I$LIBEDIT_DIR/include" \
    CXXFLAGS=" -std=c++0x" \
    LDFLAGS="-L$LIBEDIT_DIR/lib"

make -j10
make install
cd ..
```
Note that pcre, swig, libedit are mandatory to get lldb compiled. 

Finally to use clang just add the following lines to your ~/.bashrc:
```
if [ -z $CLANG_DIR ] ; then
   export CLANG_DIR=$WORK/build.packages/clang
   export clangVersion=3.3
   
   if [ ! -d $CLANG_DIR/clang-$clangVersion ]; then
      echo $CLANG_DIR/clang-$clangVersion "do not exist"
      echo "Please check"
      exit 1
   fi
   
   export LD_LIBRARY_PATH=$CLANG_DIR/clang-$clangVersion/lib:$LD_LIBRARY_PATH
   export PATH=$CLANG_DIR/clang-$clangVersion/bin:$PATH
fi
```

Note: right now only 3.3 version is compiling on SuperMuc

