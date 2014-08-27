[Homebrew](http://brew.sh) is a packaging system for OSX. In order to satisfy the needs of Feel++, Homebrew and the associated Tap Homebrew-science have been forked by the feelpp consortium here
 - [feelpp/homebrew](https://github.com/feelpp/homebrew)
 - [feelpp/homebrew-science](https://github.com/feelpp/homebrew-science)

In order to build Feel++ from Homebrew, do the following prerequisite for Homebrew:
 * install xcode and associated command line tools
```
xcode-select --install
```
 * install [Xquartz macosforge](https://xquartz.macosforge.org)

Then just execute the following commands 

```
ruby -e "$(curl -fsSL https://raw.github.com/feelpp/homebrew/go/install)"
brew install open-mpi --c++11
brew install boost --without-python --without-single --without-static --with-mpi --c++11
brew tap feelpp/science && brew install ann && brew install gmsh && brew install petsc && brew install hdf5
```

or much simpler
```
# install homebrew tools
ruby -e "$(curl -fsSL https://raw.github.com/feelpp/homebrew/go)"
# install feel++ and associated dependencies (gmsh, petsc, open-mpi, boost, ...)
brew tap feelpp/science && brew install feelpp
```

Before installing boost, you have to link open-mpi via the command brew link open-mpi.
If you have permission error message, for example like :
```
Error: Could not symlink file: /usr/../Repository/file.h
/usr/../Repository is not writable. You should change its permissions.
```
Then write 
```
sudo chown -R $(whoami) /usr/../Repository
```