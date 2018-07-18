The following paragraphs provide an overview on the xtalsim library to allow
a higher level of control when running simulations.

__Quick Links__

[File Handling](Library-Internals#file-handling) \
[Configuration Files](Library-Internals#configuration-files) \
[Internal Data Structures and Functions](Library-Internals#internal-data-structures-and-functions)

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
common elements in the [XML](Library-Internals#xml) and [JSON](Library-Internals#json)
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
[here](Library-Internals#file-handling)). 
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
[periodic table](Library-Internals#periodictable) has to be provided.

## Internal Data Structures and Functions

### Simulation Box

The structure that shall be investigated is internally represented by a
_SimulationBox_ object. It can be created easily by the command

```C++
SimulationBox simbox(dim);
```

where _dim_ represents the growth direction, which is perpendicular to the
layer planes and has to be either
(0,1,2). For better usability we decided to map these values to (1,2,3) in our
reference implementations  as these are more intuitive. It is
not possible to alter this value later on, meaning that a simulation box can
only grow in one direction.

To make simulation boxes reusable accross several applications it can be
ex- and imported to and from files with the simple commands:

```C++
XmlHandler xmlHandler;
std::shared_ptr<SimulationBox> simbox;
xmlHandler.get(simbox, <Periodic Table>);

// alter simulation box

XmlHandler xmlHandlerOut;
xmlHandlerOut2.set(*simbox, <Periodic Table>);
xmlHandlerOut2.save(<File Name>);
```

### Lattice creation

Once you have the simulation box object you can start creating the actual
lattice. Currently only zincblende structures are supported. For that simply

```C++
simbox.createZincblende(count, material);
```

has to be called where _count_ defines how many atomic layers are
created. If a lattice was already started the in-plane components are ignored
and only the one in growth direction is used to extend the lattice. Note
that every new material starts with a cation layer so it is 
advised to set _count_ to an even number, such that the topmost layer is an
anion one. The library allows in principle to stack two cation layers on top
of each other, yet this will lead to undefined results as only cation-anion
potentials are implemented at present.

As the lattice is part of the [simulation box](Library-Internals#simulationbox) 
it is automatically ex- and imported together with it.

### Energy Calculation

The total energy is used as a general metric to determine the stability of
generated and modified lattices. To calculate it in a reasonable amount of
time we utilizte Tersoff Potentials, which have several parameters. The 
input files follow the format:

__XML__

```xml
<?xml version="1.0"?>
<tersoff>
    <global>
        <Rcut>Double</Rcut>
        <RcutConventional>Double</RcutConventional>
        <DD>Double</DD>
    </global>
    <potential>
        <name>Stringe</name>
	    <element1>String</element1>
        <proton1>Integer</proton1>
        <neutron1>Integer</neutron1>
	    <element2>String</element2>
        <proton2>Integer</proton2>
	    <neutron2>Integer</neutron2>
        <mode>String</mode>
        <gamma>Double</gamma>
        <S>Double</S>
        <beta>Double</beta>
        <delta>Double</delta>
        <D0>Double</D0>
        <R0>Double</R0>
        <C>Double</C>
        <D>Double</D>
        <H>Double</H>
        <N>Double</N>
        <Rcut>Double</Rcut>
        <DD>Double</DD>
        <lambda>Double</lambda>
    </potential>
</tersoff>
```

__JSON__

```json
{
	"tersoff" : 
	[
		{
			"A" : Double,
			"B" : Double,
			"C" : Double,
			"D" : Double,
			"D0" : Double,
			"DD" : Double,
			"H" : Double,
			"N" : Double,
			"R0" : Double,
			"Rcut" : Double,
			"S" : Double,
			"beta" : Double,
			"delta" : Double,
			"element1" : String,
			"element2" : String,
			"gamma" : Double,
			"lambda" : Double,
			"lambda3" : Double,
			"mode" : String,
			"mu" : Double,
			"name" : String,
			"neutron1" : Integer,
			"neutron2" : Integer,
			"proton1" : Integer,
			"proton2" : Integer
		}
	]
}
```

