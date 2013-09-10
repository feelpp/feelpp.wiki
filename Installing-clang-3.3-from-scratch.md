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