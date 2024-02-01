1) Surfaces with open edge can now be handled.

2) Changing tsi output precision (needed for big ts files). 
For this, change the below line in the SimDef.h file and recompile the code.
#define G_tsiPrecision     "18.10"