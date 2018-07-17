The following open-source codes are embedded in to xtalsim:

## Templatized C++ Command Line Parser Library (TCLAP)

To process the command line parameters we included
[TCLAP](http://tclap.sourceforge.net/) and slightly modified it to our
needs. This library allows an easy definition of the single parameters
and also automatically generates a description, which can be displayed
with the parameter -h.

## Easylogging++

For logging purposes we use the highly adaptable tool
[Easylogging++](https://github.com/muflihun/easyloggingpp). It provides the
possibility to show messages on screen and to print it to files.

## pugixml

To read an write XML files we integrated [pugixml](http://pugixml.org). Our own
class
XmlHandler is just responsible for filling internal objects with read data or
read data from internal objects and fill the pugixml data structures.

## JsonCpp

In the same fashion JSON files are read, whereat we use in this case
[JsonCpp](https://github.com/open-source-parsers/jsoncpp). The internal class
responsible to communicate with it is called JsonHandler.


