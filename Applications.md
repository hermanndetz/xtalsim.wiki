The following sections describe the the individual applications that are provided with the xtalsim suite. These allow to realize basic simulations and illustrate the use of the library functions in libXtalsim.

* LatticeGenerator
* InterfaceGenerator
* Optimizer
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

```
LatticeGenerator --config ../src/doc/ex1/latticeConfig.xml
LatticeGenerator --config ../src/doc/ex1/latticeConfig.xml --material-name GaSb -i ../data/InAs_GaSb/lattice.xml --xyz ../data/InAs_GaSb/step2.xyz 
LatticeGenerator --config ../src/doc/ex1/latticeConfig.xml -i ../data/InAs_GaSb/lattice.xml --xyz ../data/InAs_GaSb/step3.xyz
```

using the example configuration in [latticeConfig.xml](examples/ex1/latticeConfig.xml).

