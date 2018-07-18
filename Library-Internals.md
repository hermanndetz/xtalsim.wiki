The following paragraphs provide an overview on the xtalsim library to allow
a higher level of control when running simulations.

## File Handling

To ease the handling of input and output data we introduced the possibility to
read from and write to files. Currently XML, JSON and CSV formats are
supported. Besides the previously introduced \ref config "configuration files"
there are additional file formats that can be read and used to fill internal
objects. 

<!-- ###############  SUBSUBSECTION  ################################# -->

### XML

To read an write XML files we integrated [pugixml](http://pugixml.org). Our own
class
XmlHandler is just responsible for filling internal objects with read data or
read data from internal objects and fill data structures of
[pugixml](http://pugixml.org). The handling is straight forward:

```C++
XmlHandler handler;
handler.load(FILE_1); // read content of FILE_1 and fill internal data structure
handler.get(INTERNAL_OBJECT_1); // fill object INTERNAL_OBJECT_1 with data from FILE_1
handler.set(INTERNAL_OBJECT_2); // set internal data structure with data from INTERNAL_OBJECT_2
handler.save(FILE_2); // writer internal data to FILE_2
```

### JSON

In the same fashion JSON files are read, whereat we use in this case
[JsonCpp](https://github.com/open-source-parsers/jsoncpp). The internal class
responsible to communicate with it is called JsonHandler. Its usage is
equivalent to the previously shown XmlHandler.

```C++
JsonHandler handler;
handler.load(FILE_1); // read content of FILE_1 and fill internal data structure
handler.get(INTERNAL_OBJECT_1); // fill object INTERNAL_OBJECT_1 with data from FILE_1
handler.set(INTERNAL_OBJECT_2); // set internal data structure with data from INTERNAL_OBJECT_2
handler.save(FILE_2); // writer internal data to FILE_2
```


<!-- CSV section still missing -->

## Configuration Files

Configuration files are used to control the behaviour of the reference
implementations, whereas the latter have been design to prefer command line
parameters over those specified in the configuration files. This allows the
usage of the same configuration files multiple times, always overriding just the
desired parameters.

Two input formats are supported, XML and JSON. Template files for both
formats can be found \ref configFiles "here". Please note that for
different applications only a subset of
these are mandatory, so you do not have to specify all of them all the time.

### Periodic Table

Xtalsim requires information about each single element to distinguish atoms
inside the lattice. These information are stored in the class PeriodicTable.
To ease the handling It is possible to read the data from files. We already
provided the most 
common elements in the [XML](LibraryInternals#xml) and [JSON](LibraryInternals#json)
format. The
entries follow the following format: 

__XML__

```xml
<?xml version="1.0"?>
<periodic_table>
  <element>	
    <name>String</name>
    <symbol>String</symbol>	
    <proton>Integer</proton>
    <neutron>Integer</neutron>
    <period>Integer</period>
    <group>Integer</group>
    <mass>Double</mass>
    <weight>Double</weight>
    <color>#RRGGBB</color>
  </element>
</periodic_table>
```

__JSON__

```json
{
	"periodic_table" : 
	[
		{
			"color" : "#RRGGBB",
			"group" : Integer,
			"mass" : Double,
			"name" : String,
			"neutron" : Integer,
			"period" : Integer,
			"proton" : Integer,
			"symbol" : String,
			"weight" : Double
		}
	]
}
```

To read the periodic table from a file the following steps have to be carried out (please
note that the _xmlHandler_ can easily be replaced by the _jsonHandler_):

```C++
XmlHandler xmlHandler;
xmlHandler.load(<input_file>);
PeriodicTable periodicTable;
xmlHander.get(periodicTable);
```

### Materials

In the previous example we have used the class Material to define the material
for the created lattice. We just stated that the material has to be defined
somehow but not how it is actually done. There are different methods available
but the most comfortable one is reading it from input files (more on these
[here](LibraryInternals#filehandling)). For this purpose we already defined the most common
materials (for details see \ref materialFiles "here").
Please note that the name is used to identify each material, so it should be
chosen uniquely. The entries follow the shown structure:

__XML__

```xml
<?xml version="1.0"?>
<material-collection>
  <material>
    <name>String</name>
    <cation>
      <element>String</element>
      <proton>Integer</proton>
      <neutron>Integer</neutron>
      <share>Double</share>
    </cation>
    <anion>
      <element>String</element>
      <proton>Integer</proton>
      <neutron>Integer</neutron>
      <share>Double</share>
    </anion>
    <c11>Double</c11>
    <c12>Double</c12>
    <c44>Double</c44>  
    <lattice-constant>Double</lattice-constant>
  </material>
</material-collection>
```

__JSON__

```json
{
	"material-collection" : 
	[
		{
			"anions" : 
			[
				{
					"element" : String,
					"neutron" : Integer,
					"proton" : Integer,
					"share" : Double
				}
			],
			"c11" : Double,
			"c12" : Double,
			"c44" : Double,
			"cations" : 
			[
				{
					"element" : String,
					"neutron" : Integer,
					"proton" : Integer,
					"share" : Double
				}
			],
			"lattice-constant" : Double,
			"name" : String
		}
	]
}
```

It is also possible to declare materials on the command line. Details can be
found in the description of the single modules.

To get a material from a file the following steps have to be carried out (please
note that the _xmlHandler_ can easily be replaced by the _jsonHandler_):

```C++
XmlHandler xmlHandler;
xmlHandler.load(<input_file>);
MaterialCollection collection;
xmlHander.get(collection, periodicTable);
const Material material=collection.getByName(<material_name>);
```

To read the materials it is necessary to provide the earlier described
[periodic table](LibraryInternals#periodictable) has to be provided.
