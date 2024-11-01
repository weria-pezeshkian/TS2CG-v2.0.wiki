### Enhanced Triangulated Surface Support
PLM now supports triangulated surfaces with open edges. This enhancement is particularly beneficial for working with subsections of resolved structures from Cryo-EM and ET.

### New PUC Intermediate Script
A Python-based intermediate script `PUC` has been added to allow file modifications. This tool simplifies preprocessing and customization of data files.

### Customizable Command-line Options and Output Precision
Several command-line keys and output precision options can now be customized. For example, large .ts files can be accommodated by modifying SimDef.h. To adjust precision, edit the following line in the SimDef.h file and recompile the code:

`#define G_tsiPrecision "18.10"`