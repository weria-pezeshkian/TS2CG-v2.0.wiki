### Enhanced Triangulated Surface Support
PLM now supports triangulated surfaces with open edges. This enhancement is particularly beneficial for working with subsections of resolved structures from Cryo-EM and ET.

### New PUC Intermediate Script
A Python-based intermediate script `PUC` has been added to allow file modifications. This tool simplifies preprocessing and customization of data files.


### Changing the Command Line Keywords for PLM and PCG

One can easily modify the command line keywords by editing the C++ code. In PLM, changes can be made in the `SimDef.h` file, and for PCG, the changes should be made in the `Def.h` file.

For example, for TS file loading, the keyword is `-TSfile`, as defined in the line below in the `SimDef.h` file:

```
#define Def_TSfile     "-TSfile"
```

To change this to `-in_tsi`, modify it as follows:

```
#define Def_TSfile     "-in_tsi"
```

### Customizable Command-line Options and Output Precision
Several command-line keys and output precision options can now be customized. For example, large .ts files can be accommodated by modifying SimDef.h. To adjust precision, edit the following line in the SimDef.h file and recompile the code:

`#define G_tsiPrecision "18.10"`