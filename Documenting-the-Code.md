# Documenting the Code
Feel++ uses Doxygen to generate online documentation. 
In order to keep it clear there are some rules to know before you put comments in the code.

##### Table of Contents
[Extraction Rules](#rules)  
[Special Command Blocks](#blocks)  
[Usual Commands](#commands)  
[Layout Example](#example)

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


<a name="commands"/>
# Usual Commands
There are the commands to know and to use.  
For some examples see [Layout Example](#example)
* \brief : to start the brief description. This commands ends with an empty line and then detailed description follows.
* \name [(header)] : turns a comment block into a header definition of a member group. The comment block should be followed by a '//@{ ... //@}' block containing the members of the group.
* \param : to describe parameters
* \return : to describe output
* \cond [(MACRO)] ... \endcond : to exclude a part of code. [(MACRO)] is an optional flag. 
* \page <name> : declare the current block as a new page
* \snippet <filename> <marker> : include the fragment of a source file.

You can also use 
* \author
* \date
* \see

For more commands, see [Doxygen Commands](http://www.stack.nl/~dimitri/doxygen/manual/commands.html)

<a name"example"/>
# Layout Example
```
namespace Feel
{

/**
 * \brief Brief description of the class Example
 *
 * there is the detailed description
 * which can be written on several lines
 * you can also include math formulas
 * using latex syntax with the special command '\f$'
 * example : \f$ |\Omega |=\int_\Omega 1 \f$
 * The detailed description ends there.
 * 
 * \author Feel++ Consortium
 * \see http://www/feelpp.org
 * \date 2013-05-02
 */
class Example
{
public:

    /** \name Constructors, destructor
     */
    //@{

    Example( type1 param1, type2 param2=value2 );
    Example();
    virtual ~Example();

    //@}


    /** \name Operator overloads
     */
    //@{

    /**
     * \brief assignment operator
     */
    Example& operator=( Example const& __g );

    //@}


    /** \name Accessors
     */
    //@{

    /**
     * \return data1 value
     */
    type1 accessor1() const
        {
            return M_data1;
        }

    /**
     * \brief get the value of the second data
     * \return the data2 value
     */
    type2 acessor2() const
        {
            return M_data2;
        }

    //@}

    /** \name  Mutators
     */
    //@{

    /**
     * \brief set the data1
     */
    type1 setData1( int dim )
        {
            M_data1 = dim;
        }

    //@}


    /** \name  Methods
     */
    //@{

    /**
     * \brief a brief description of methode1
     * 
     * there is a detailed description of
     * the methode1
     * \param parameter1 this a description of the first parameter
     * \param parameter2 this a description of the second paramter
     * \return this is a description of the output
     */
     type1 methode1( ptype1 parameter1, ptype2 parameter2);

    //@}

private:

   // All private data wont be documented

protected:
    /// this is a short description of the following object
    object1;

};


/// \cond DETAIL
All the code between '\cond DETAIL' and '\endcond' wont be documented.
Use this command to hide obsolete or useless parts.
/// \endcond

// The following boost function wont be documented
BOOST_PARAMETER_FUNCTION(
    ( typename exampletype ), // return type
    examplefun,    // 2. function name

    tag,           // 3. namespace of tag types

    ( required
      ( param, * )
        )
    ( optional
         )
{ }

}
```











