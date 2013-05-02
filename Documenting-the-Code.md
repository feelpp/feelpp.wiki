# Documenting the Code
Feel++ uses Doxygen to generate online documentation. 
In order to keep it clear there are some rules to know before you put comments in the code.

##### Table of Contents
[Extraction Rules](#rules)  
[Special Command Blocks](#blocks)

<a name="rules"/>
# Extraction Rules
* Only files in following paths are read : "feelpp/feel/", "feelpp/doc/api/" and "feelpp/doc/manual/".
* Only .ccp, .hpp and .doc files are read.
* All documented objects are extracted (excepted BOOST objects)
* Non-documented class are not extracted.
* Non-documented functions in documented class are extracted
* Private objects are not extracted

<a name="clocks"/>
# Special Command Blocks