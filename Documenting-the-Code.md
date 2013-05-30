<a name="documenting">
# Documenting the Code
Feel++ uses Doxygen to generate online documentation. 
In order to keep it clear there are some rules to know before you put comments in the code.

##### Table of Contents
[Extraction Rules](#rules)  
[Special Command Blocks](#blocks)  
[Usual Commands](#commands)  
[Including Formulas](#formulas)  
[Template : Documenting a Class](#classTemplate)  
[Template : Create a new Page](#pageTemplate)  
[Nightly executed code to generate the doc](#pageGenereDoc)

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
For some examples see [class template](#classTemplate) or [page template](#pageTemplate)
* \brief : to start the brief description. This commands ends with an empty line and then detailed description follows.
* \name [(header)] : turns a comment block into a header definition of a member group. The comment block should be followed by a '//@{ ... //@}' block containing the members of the group.
* \param : to describe parameters
* \return : to describe output
* \cond MACRO ... \endcond : to exclude a part of code. MACRO is an optional flag. 
* \page ref name : declare the current block as a new page
* \subpage ref : declare existing page as a subpage in current block.
* \snippet filename marker : quote fragment of a source file.

You can also use 
* \author
* \date
* \see

For more commands, see [Doxygen Commands](http://www.stack.nl/~dimitri/doxygen/manual/commands.html)

<a name="formulas">
# Including Formulas
Doxygen allows you to put LaTeX formulas in the output.
There are three ways to include formulas in the documentation.

* Using in-text formulas that appear in the running text. 
These formulas should be put between a pair of \f$ commands :
```
The distance between \f$(x_1,y_1)\f$ and \f$(x_2,y_2)\f$ is \f$\sqrt{(x_2-x_1)^2+(y_2-y_1)^2}\f$.
```

* Unnumbered displayed formulas that are centered on a separate line. These formulas should be put between \f[ and \f] commands. An example:
```
  \f[
    |I_2|=\left| \int_{0}^T \psi(t) 
             \left\{ 
                u(a,t)-
                \int_{\gamma(t)}^a 
                \frac{d\theta}{k(\theta,t)}
                \int_{a}^\theta c(\xi)u_t(\xi,t)\,d\xi
             \right\} dt
          \right|
  \f]
```

* Formulas or other latex elements that are not in a math environment can be specified using \f{environment}, where environment is the name of the LaTeX environment, the corresponding end command is \f}. 
Here is an example for an equation array :
```
   \f{eqnarray*}{
        g &=& \frac{Gm_2}{r^2} \\ 
          &=& \frac{(6.673 \times 10^{-11}\,\mbox{m}^3\,\mbox{kg}^{-1}\,
              \mbox{s}^{-2})(5.9736 \times 10^{24}\,\mbox{kg})}{(6371.01\,\mbox{km})^2} \\ 
          &=& 9.82066032\,\mbox{m/s}^2
   \f}
```





<a name="classTemplate"/>
# Template : Documenting a new Class
You can see html output [there](http://feelpp.github.io/feelpp/develop/classFeel_1_1Example.html)
```
namespace Feel
{

/**
 * \brief Brief description of the class Example
 *
 * there is the detailed description
 * which can be written on several lines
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
     * \param parameter2 this a description of the second parameter
     * \return this is a description of the output
     */
     type1 methode1( ptype1 parameter1, ptype2 parameter2);

    //@}

private:

   // Private data wont be documented

protected:
    /// this is a short description of object1
    object1;

};

}


/// \cond DETAIL

// All the code between '\cond DETAIL' and '\endcond' wont be documented.
// Use this command to hide obsolete or useless parts.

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
                         )
```

<a name="pageTemplate">
# Template : Create a new Page
There is 2 ways to create a new page in manual :
* edit a new .doc file 
* add a command block in the corresponding .cpp file (prefered)

Pages hierarchical structure can be edited in "feelpp/doc/api/pages.doc"

There is a layout example for documentation pages. You can see html output [there](http://feelpp.github.io/feelpp/develop/Layout.html)
```
/**
\page Layout Layout Example
\author Feel++ Consortium
\date 2013-05-06

\tableofcontents

In this section we present some useful commands to edit new pages.
You can create cross references using \ref Layout .

Use section / subsection commands to structure your page.
The following template is prefered

\section Example_Description Description
This is our first section.
You can eventually describe here the physical problem.

\subsection Description_First First sub section


\section Example_Theory Theory
Explain mathematical theory / variational formulation.
You can use Latex formulas style. There are some syntax example :

Inline formulas \f$ \delta=\int_\Omega 1 dx\f$ works and Latex keywords aswell :
\verbatim
\f{equation}
\left\{
\begin{aligned}
   -\Delta u & =  f & \text{on}\;\Omega \;, \\
            u & =  0 & \text{on}\;\partial\Omega \;,\\
\end{aligned}
\right.
\f}
where \f$u\in\Omega\f$ is the unknown "trial" function and \f$\Omega\f$ the domain.
\endverbatim
results in :
\f{equation}
\left\{
\begin{aligned}
   -\Delta u & =  f & \text{on}\;\Omega \;, \\
            u & =  0 & \text{on}\;\partial\Omega \;,\\
\end{aligned}
\right.
\f}
where \f$u\in\Omega\f$ is the unknown "trial" function and \f$\Omega\f$ the domain.

\section Example_Implementation Implementation
There we present the Feel++ code using the following command :
\verbatim
\snippet example.cpp marker1
\endverbatim
Where example.cpp contains following line :

\verbatim
/// [marker1]
int main(){
  int example = 0;
  return example;
}
/// [marker1]
\endverbatim

which results in
\snippet example.cpp marker1


\section Example_Results Results
Present your results in this section.
You can use html syntax to integrate figures.
There is an example :

<center>
<table border=0px>
<tr>
  <td>\image html mode-0.png</td>
  <td>\image html mode-1.png</td>
  <td>\image html mode-2.png</td>
</tr>
<tr>
  <td><center>first mode</center></td>
  <td><center>second mode</center></td>
  <td><center>third mode</center></td>
</tr>
<tr>
<th align="center" colspan="3">Three eigenmodes</th>
</tr>
</table>
</center>

Note that image files have to be in one of the following directory :
\li "@FEELPP_HOME_DIR@/doc/manual/pngs/"
\li "@CMAKE_CURRENT_SOURCE_DIR@/pngs/"
\li "@FEELPP_HOME_DIR@/doc/figures/"

*/
```

<a name="pageGenereDoc"/>
# Nightly executed code to generate the doc
The following part of code is executed nightly on the virtual host cp-debian (see V. Huber for modifications).
Its purpose is to generate the documentation associated to the develop branch.

```
#!/bin/bash

cd $HOME
cd feelpp
git pull
cd ../buildDoc
cmake ../feelpp
make doxygen
rm -rf ~/cloneGhPages/feelpp/develop/*
cp -rf doc/api/html/* ~/cloneGhPages/feelpp/develop
cd ~/cloneGhPages/feelpp
git add *
git commit -a -m "Night update"
git push
```

