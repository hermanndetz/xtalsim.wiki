The following sections describe the the individual applications that are provided with the xtalsim suite. These allow to realize basic simulations and illustrate the use of the library functions in libXtalsim.

* [LatticeGenerator](#latticegenerator)
* InterfaceGenerator
* Optimizer
* Evaluator
* Extractor
* Visualize

All applications can either be configured via command line parameters or via configuration files. Command line arguments always override settings defined in files.

##LatticeGenerator
(#latticegenerator)

As its name indicates this application is responsible to create the crystal
lattice and place the atoms at their corresponding positions. Currently only
zincblende lattices are supported. The growth dimension can be set for the first
layer only, afterwards the previously set one is used. In one run only one
material is inserted and afterwards written exported to a file. To create
several layers the application has to be run several times.

In our example we want to create three layers so we run

```sh
LatticeGenerator --config ../src/doc/ex1/latticeConfig.xml
LatticeGenerator --config ../src/doc/ex1/latticeConfig.xml --material-name GaSb -i ../data/InAs_GaSb/lattice.xml --xyz ../data/InAs_GaSb/step2.xyz 
LatticeGenerator --config ../src/doc/ex1/latticeConfig.xml -i ../data/InAs_GaSb/lattice.xml --xyz ../data/InAs_GaSb/step3.xyz
```

using the example configuration in [latticeConfig.xml](examples/ex1/latticeConfig.xml).

```xml
<?xml version="1.0"?>
<config>
  <periodic-table>../input/elements.xml</periodic-table>
  <tersoff>../input/tersoff.xml</tersoff>
  <material-file>../input/materials.xml</material-file>
  <material-name>InAs</material-name>
  <size>
    <dimension1>28</dimension1>
    <dimension2>28</dimension2>
    <dimension3>8</dimension3>
  </size>
  <growth-dimension>3</growth-dimension>
  <switch>calc-energy</switch>
  <neighbor-layers>1</neighbor-layers>
  <output>../data/InAs_GaSb/lattice.xml</output>
  <xyz>../data/InAs_GaSb/step1.xyz</xyz>
  <log>../data/InAs_GaSb/lattice.log</log>
</config>
```

At the beginning several required input files are defined. These are described in more detail [here](here). Since we want to start with _InAs_ we specify it by name
(_material-name_). The lattice shall be 28 atomic layers in _x_ and
_y_ direction and just 8 in the _z_ one (_size_) as the latter is
the designated growth direction (_growth-dimension_). We also want
to calculate the energy of the structure at the end, so the switch 
_calc-energy_ is activated. For this we also have to define how many
neighbors are considered. in this case only those which are at most
one atomic layer apart in each direction
(_neighbor-layers_). Finally output files are defined which will be
described in detail [here](here).

To create the first layer we just have to call the LatticeGenerator we
this configuration file. It creates 28x28x8 atomic layers and
populates it with _InAs_ in a zincblende lattice configuration. For
the second run can use the same configuration file but we have to
change the material name to _GaSb_ and define the output file from
the previous run as the current input file, such that the previous
lattice is extended. Otherwise a new one would be started. Please note
that output and input file are allowed to be the same, so we do not
need temporary files. In addition we now define a different _XYZ_
file such that it is afterwards possible to investigate the single steps.
In the third step we essentially repeat the second one with the
difference that the material name is now _InAs_ again and a different
_XYZ_ is chosen. Finally the complete lattice was created and can be
found in the output file.

