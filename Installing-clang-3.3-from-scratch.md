Copied from: http://acuasi.alaska.edu/2013/06/21/compile-and-use-llvm-3-3-on-os-x/

```

cd ~
svn co http://llvm.org/svn/llvm-project/llvm/tags/RELEASE_33/final llvm33
cd llvm33/tools
svn co http://llvm.org/svn/llvm-project/cfe/tags/RELEASE_33/final clang
cd ../..
mkdir llvm33build
cd llvm33build
cmake -DCMAKE_BUILD_TYPE=Release -G "Unix Makefiles" ../llvm33
make
```