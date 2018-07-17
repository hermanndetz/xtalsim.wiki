The following sections describe the the individual applications that are provided with the xtalsim suite. These allow to realize basic simulations and illustrate the use of the library functions in libXtalsim.

* [LatticeGenerator](Applications#latticegenerator)
* [InterfaceGenerator](Applications#interfacegenerator)
* [Optimizer](Applications#optimizer)
* Evaluator
* Extractor
* Visualize

All applications can either be configured via command line parameters or via configuration files. Command line arguments always override settings defined in files.

## LatticeGenerator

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

## InterfaceGenerator

The InterfaceGenerator introduces an energetically optimized interface in an
existing lattice between two layers of differing materials. In our
example we want to generate the roughness between the first (\a InAs)
and second (\a GaSb) layer. A detailled description of the complete
procedure can be found \ref interfaceCreation "here".

To start the generation we execute

```sh
InterfaceGenerator --config ../src/doc/ex1/interfaceConfig.xml
```

with the configuration file [interfaceConfig.xml](examples/ex1/latticeConfig.xml)

```xml
<?xml version="1.0"?>
<config>
  <periodic-table>../input/elements.xml</periodic-table>
  <tersoff>../input/tersoff.xml</tersoff>
  <input>../data/InAs_GaSb/lattice.xml</input>
  <material-file>../input/materials.xml</material-file>
  <material-name>InAs</material-name>
  <start-index>8</start-index>
  <stop-index>14</stop-index>
  <interface-atoms>5</interface-atoms>
  <interface-positions>10</interface-positions>
  <max-displacement>3e-2</max-displacement>
  <runs>5</runs>
  <neighbor-layers>1</neighbor-layers>
  <output>../data/InAs_GaSb/interface.xml</output>
  <log>../data/InAs_GaSb/interface.log</log>
  <journal-preamble>../data/InAs_GaSb/journal/</journal-preamble>
  <xyz>../data/InAs_GaSb/interface</xyz>
</config>
```

After the input files are defined we specify which material should be
used for the interface (_material-name_), in our case _InAs_, the
index of the layer the interface should start at (_start-index_) and
where it should stop (_stop-index_). Please note that these indices
start at 0, meaning that the 8th layer is in this case the first
atomic layer of _GaSb_. Furthermore it is defined how many interface
atoms shall be introduced (_interface-atoms_) and how many different
positions for each single one shall be examined
(_interface-positions_). The following parameters
(_max-displacement_, _runs_ and _neighbor-layers_) are required
by the following local optimization step. For a detailled description
of these please refer to [interface generation](). Finally several output
files and paths are defined, e.g., where to write the log or journal (a 
log that can be processed automatically) file to. A description on these
can be found [output files]().

## Optimizer

The interface is already locally optimized, the whole crystal however
is not. This is carried out using the application Optimizer. It is capable
of scaling (parts of) the crystal and relaxing the bonds by Metropolis
Monte Carlo simulations, which
displace each atom in a random direction by a random amount and check
if the total energy was reduced.

In our example we run the Optimizer as follows:

```sh
Optimizer --config ../src/doc/ex1/optimizerConfig.xml
```

with the configuration file
[optimizerConfig.xml](examples/ex1/optimizerConfig.xml)

```xml
<?xml version="1.0"?>
<config>
  <periodic-table>../input/elements.xml</periodic-table>
  <tersoff>../input/tersoff.xml</tersoff>
  <input>../data/InAs_GaSb/interface.xml</input>
  <mmc-probability>100</mmc-probability>
  <min-displacement>9e-3</min-displacement>
  <max-displacement>3e-2</max-displacement>
  <scaling-probability>10</scaling-probability>
  <min-scaling>0</min-scaling>
  <max-scaling>0.1</max-scaling>
  <neighbor-layers>1</neighbor-layers>
  <runs>200</runs>
  <check-runs>20</check-runs>
  <energy-drop>3</energy-drop>
  <reduction>3</reduction>
  <min-energy>1e-4</min-energy>
  <switch>dynamic-optimization</switch>
  <switch>print-statistics</switch>
  <output>../data/InAs_GaSb/optimized.xml</output>
  <log>../data/InAs_GaSb/optimizer.log</log>
  <xyz>../data/InAs_GaSb/optimized.xyz</xyz>
  <journal-preamble>../data/InAs_GaSb/journal/</journal-preamble>
</config>
```

For a detailled description of the single parameters please refer to
the [optimization section]().

