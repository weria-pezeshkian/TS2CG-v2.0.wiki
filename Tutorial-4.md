## Tutorial 4: Adding Protein to the Membrane

The files needed for the tutorial can be manually downloaded [here](https://github.com/weria-pezeshkian/TS2CG1.2/tree/master/Tutorials/tut4).

In this tutorial, we will add two types of proteins to a vesicle containing POPC lipids. The proteins are named **P1.gro** and **P2.gro**, which will be referred to as **protein1** and **protein2** for the remainder of this tutorial.

First, we need to select vertices for protein placement in the **.tsi** file. Afterward, we will match their corresponding names in the **.gro** file with those in the **.str** file. To achieve this, we will perform some modifications on the **.tsi** and **.str** files. 

Start by using the command below to obtain a **.gro** file containing the vertex positions of our vesicle:

```
TS2CG PLM -TSfile Sphere.tsi -bilayerThickness 0  -rescalefactor 0.2 0.2 0.2 -Mashno 0
```

Identify the vertices where you would like to place the proteins by opening the **Upper.gro** file from the **pointvisualization_data** folder in a visualization software of your choice (such as VMD). For this tutorial, we selected vertices **5** and **22** to place two copies of **protein1**, and vertex **30** for one copy of **protein2**.

Open the **Sphere.tsi** file using a text editor and scroll to the bottom to find the inclusion section. Since we want to add three proteins, change the existing **0** to **3**. On the next line, add the protein information. For each protein, you will need to provide three integer values and two float values:

1. **Protein Index**: This should start from **0**.
2. **Protein Type ID**: Use **1** for **protein1** and **2** for **protein2** (the ID can be any number, but it must match the one in **input.str**, as explained below).
3. **Vertex Index**: This is the index of the vertex where the protein will be placed.
4. **Orientation**: The last two numbers represent the orientation of the protein in the local coordinate frame of the vertex; these should be a unit two-dimensional vector.

The inclusion section of the **Sphere.tsi** file should look like this:

```
inclusion        3
0   1   5    0   1
1   1   22   0   1
2   2   30   0   1
```

---
>  **NOTE**
>
>  In this tutorial, **protein2** (**P2.gro**) represents VDAC1, or voltage-dependent anion channel 1, which is 
a pore-forming protein. For proteins like this, we need to ensure that lipid molecules do not occupy the space within the channel pore. To achieve this, we will add an exclusion section to the **.tsi** file. 
>  
>  Now, open the **Sphere.tsi** file in a text editor, and add the exclusion section at the end of the file. Since there is only one **protein2** in the system that should be free of lipids, write **1** in front of the exclusion line.
>  
>  For each pore that you want to create, you will need to provide three values:
>  
>  1. **Pore Index**: Start from **0**.
>  2. **Vertex Index**: The index of the vertex where we want to remove the points
>  3. **Pore Radius**: This is the radius of the pore that we want to create around the specified vertex.
 The exclusion section of the **Sphere.tsi** file should look like this:
>  
>  ```
>  exclusion    1
>  0     30     1
>  ```
---

Now, open **P1.gro** and **P2.gro** from the **files** folder and change the first line to reflect the names of the proteins: **protein1** and **protein2**. These files should be included at the top of your input.str file as follows:

```
include P1.gro 
include P2.gro
```

The final step is to define the proteins in the **input.str** file. In addition to including the protein **.gro** file names in the header, you also need to provide information about the protein placement:

```
[Protein List]
protein1     1     0.01     0     0     -2.5
protein2     2     0.01     0     0     -2.5
End Protein
```

The first and last lines serve as markers to indicate the beginning and end of protein definitions. The lines in between correspond to the number of unique proteins being defined.
 
In this example, there are two unique proteins, so there are two intermediate lines.

Each intermediate line contains three key pieces of information:

1. The first entry is the protein name as listed in the **.gro** file.
2. The second entry is the protein type ID, which corresponds to the ID used in the inclusion section of the **.tsi** file.
3. The third entry specifies how much the proteins should be shifted in the normal direction relative to the membrane surface.

The remaining three numbers are not utilized in the current approach. 

So, the **input.str** file will look as follows:

```
include  P1.gro
include  P2.gro
[Lipids List]
Domain  0  
; lipidnname ratio_up ratio_down  APL
POPC    1    1    0.64
End
[Protein List]
protein1     1     0.01     0     0     -2.5
protein2     2     0.01     0     0     -2.5
End Protein
```

Finally, execute **PLM** and **PCG** using the commands below (or as shown in the previous tutorials). The result should be a POPC membrane with three proteins.

```
TS2CG PLM -TSfile Sphere.tsi -bilayerThickness 3.8  -rescalefactor 4 4 4   
```
```
TS2CG PCG -str input.str -Bondlength 0.2 -LLIB ./files/Martini3.LIB -defout system    
```

A script named **run_tut4.sh** is available in the **tut4** folder. This script will generate a POPC vesicle containing three proteins (two copies of **protein1** and one copy of **protein2**) and run the TS2CG outputs using GROMACS:

1. **Energy Minimization without Solvent**: Conduct a standard energy minimization, excluding solvent from the system.
2. **Short Equilibration without Solvent**: Run a brief equilibration step without solvent.


![tut4](https://github.com/user-attachments/assets/227d143b-00bd-4e71-a009-e7422e116a6b)

**Fig. 4.** Initial structure of the created POPC vesicle containing three proteins (left) and the vesicle after a brief vacuum simulation using GROMACS (right). Visualized with VMD.
> 
