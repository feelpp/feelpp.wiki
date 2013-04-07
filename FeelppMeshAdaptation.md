#summary Feelpp MeshAdaptation.
#labels Featured

= Introduction =

This pages describe how to use mesh adaptation facilities from Gmsh API
in Feel++.

= Prerequisites =

In order to use Gmsh API in Feel++ Gmsh needs to be properly installed.
The installation procedure provided by Gmsh should be slightly changed.
In peculiar some specific headers may be added to the distributed headers
in /usr/include/gmsh :
{{{
Common/Gmsh.h
Geo/Chain.h
Solver/functionSpace.h
Solver/STensor43.h
Solver/STensor33.h
Common/OS.h
Common/Options.h
Post/ColorTable.h
Post/PViewOptions.h
Common/OpenFile.h
Common/StringUtils.h
Mesh/Field.h
Post/PViewData.h
}}}

Moreover if you want to use Anisotropic mesh Adaptation based on some metric
you need to enable tetgen 1.5 support in Gmsh. This option is activated by default.

Note that gmsh packages provided by Debian and Ubuntu do not include tetgen support
for licensing issue. You may then try instead to use gmsh-tetgen from
[http://svn.debian.org/viewsvn/debian-science/packages/getdp/trunk/ Debian Science svn repository].

==  Example ==

An example of Anisotropic Hessian based Mesh Adaptation is provided in
the manual (see doc/manual/adapt/Lshape.cpp).

Once gmsh properly installed you can run the following command to run this
example.

{{{
./LShape --config-file Lshape.cfg
}}}
