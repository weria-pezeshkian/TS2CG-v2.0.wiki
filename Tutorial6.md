## Tutorial6: Fixed Shapes

**PCG** enables the generation of membranes with specific shapes, including flat bilayers, spheres, cylinders, and other periodic structures, which can be defined as a sum of 1D Fourier modes. This process does not require a **.tsi** file.
In the **.str** file, shape information is defined as follows to create different structures.

``
Cylinder                                                                 1D Fourier Shape
[Shape Data]                                                   [Shape Data]
ShapeType    Cylinder                                     ShapeType    1D_PBC_Fourier            
Box       40     40     40                                       Box       30     10     20
Density         2                                                  Density         3      1
Thickness     4                                                  Thickness     4                                      
Radius          12                                                WallRange    0         1      0      1                        
End                                                                  Mode            1.5      1      0
                                                                        Mode            2.5      2      0
                                                                        End
                                                                                                            
Sphere                                                             Flat
[Shape Data]                                                   [Shape Data]
ShapeType    Sphere                                       ShapeType    Flat         
Box          40     40     40                                    Box       40     40     40
Density              2                                             Density         2        2
Thickness          4                                             Thickness     4  
WallDensity     1      1                                                         WallRange    0       1      0      1
DL                      0.2                                          End
Radius               15
End
``