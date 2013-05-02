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
A special comment block is a C++ style comment block with some additional markings, so doxygen knows it is a piece of structured text that needs to end up in the generated documentation. 
This next section presents some styles supported by Doxygen. For more information, see [Doxygen manual](http://www.stack.nl/~dimitri/doxygen/manual/index.html)

For each entity in the code there are two (or in some cases three) types of descriptions, which together form the documentation for that entity; a brief description and detailed description, both are optional. 

Having more than one brief or detailed description is not allowed !

As the name suggest, a brief description is a short one-liner, whereas the detailed description provides longer, more detailed documentation.

To mark a comment block as a detailed description you can use the JavaDoc style, which consist of a C-style comment block starting with two *'s, like this:
```
    /**
     * ... text ...
     */
```
the intermediate *'s are optional, so
```
    /**
     ... text ...
    */
```
is also valid.


