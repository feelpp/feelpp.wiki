[Homebrew](http://brew.sh) is a packaging system for OSX. In order to satisfy the needs of Feel++, Homebrew and the associated Tap Homebrew-science have been forked by the feelpp consortium here
 - [feelpp/homebrew](https://github.com/feelpp/homebrew)
 - [feelpp/homebrew-science](https://github.com/feelpp/homebrew-science)

In order to build Feel++ from Homebrew, do the following:
```
ruby -e "$(curl -fsSL https://raw.github.com/feelpp/homebrew/go)"
brew install open-mpi --c++11
brew install boost --without-python --without-single --without-static --with-mpi --c++11
brew tap feelpp/science && brew install ann && brew install gmsh && brew install petsc && brew install hdf5
```
