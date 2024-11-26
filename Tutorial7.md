## Tutorial 7: Placing Lipids Based on Favored Curvature

In this tutorial, we will create a curved lipid bilayer containing POPC and cardiolipin (CDL0) where the lipids will be placed based on their preferred curvature. Bringing the output of TS2CG closer to equilibrium. 

The following equation is implemented into **TS2CG DOP** and by setting values for $C_0$ and $k$ we can decide where to place which lipid: 

$e^{-k(C_1+C_2-C_0)^2}$

Where $C_0$ refers to the initial curvature and is defined for the individual lipid-type whereas $k$ is the same for all lipid-types. 

For example, it is known that cardiolipin favors negatively curved regions and so we can choose $C_0$ for cardiolipin so that the equation becomes negative and TS2CG will place cardiolipin in the negatively curved regions of the membrane. A higher value of k enhances the lipid placement

The workflow for the lipid placement is to first create a point folder with PCG then modify the point folder using **DOP** and then build the lipid bilayer using **PCG** again.

**Step 1. Create a point folder using **PCG**.**

Creating a **point** folder using PCG only requires a **.str** in the working directory. In **PCG** there is a flag **-WPointDir** which creates the **point** folder. In this tutorial, we use the 1D Fourier shape. The **.str** in this tutorial is provided and looks like this:

```
[Lipids List]
;lipidnname ratio_up ratio_down  APL
POPC 1  1  0.64 ;Not necessary in this step but shouldn´t be removed.
End
 [Shape Data]
 ShapeType 1D_PBC_Fourier
 Box    30    10    20
 WallRange    0     1    0    1
 Density      3     1
 Thickness    4
 Mode        1.5    1    0
 Mode        2.5    2    0
 End
```

Start by using the command below to obtain a **point** folder containing two files called **InnerBM.dat** and **OuterBM.dat** for our One_D_Fourier shape: 

```
TS2CG PCG -str One_D_Fourier.str -function analytical_shape -WPointDir 
```

**Step 2. Modify point folder using DOP.**

In this step we aim to modify the point folder from the previous step in a way that PCG (in the next step) knows where to place which lipids. 

Modifying the point folder requires a **domain_input.txt** which is provided but you can always use

```
TS2CG DOP -h
```

to see what it should look like and try your own. The **domain_input.txt** specifies which lipids to use, how much of each lipid, C0 for the different lipids, and area per lipid. In this tutorial 7:3 of POPC and CDL0 is used, C0 is 0 for POPC and -0.5 for CDL0: 

```
; domain lipid percentage c0 density
0 POPC .7 0.0 0.64
1 CDL0 .3 -0.5 1.2
```

Now you only have one more variable to define, namely **k**, which is defined by a flag in the TS2CG DOP command. In this tutorial we suggest that you choose 10 as the first **k** value but we strongly recommend trying other values of **k** as well to learn the impact of the variable. 

Use the following command to modify the point folder: 

```
TS2CG DOP -i domain_input.txt -ni One_D_Fourier_DOP.str -k 10
```

This should provide you with a new and updated **point** folder and a new **.str** called **One_D_Fourier_DOP.str** containing information about the different domains based on the **domain_input.txt**. 

**Step 3. Build a bilayer based on modified point folder using PCG.**

Finally, in this step you will use PCG as done in previous tutorials but with the files provided by DOP in the previous step. Namely, the modified **point** and **One_D_Fourier_DOP.str**. 

Execute PCG using the command below to build the membrane: 

```
TS2CG PCG -dts point -str One_D_Fourier_DOP.str -LLIB Martini3.LIB
```

You should now have obtained **output.top** and **output.gro**. The latter can be visualized using VMD or your preferred visualization software. The CDL0s should now be placed where the curvature is negative as visualized picture below for reference where CDL0 is represented by the magenta color. 

![tut7](https://github.com/user-attachments/assets/f862dc71-89d6-489c-8f53-13951899649c)

> ---
> **NOTE:**
> 
> Finding a good $C_0$ value is a matter of trial and error or more rigorous studies into the distribution of lipids in a membrane. When you move on to your own systems test various $C_0$ and in combination with different values of $k$ until you obtain the aspired outcome. Furthermore, if you wish to compare different outcomes remember to change the name of the new **.str**, **output.gro** and **output.top** since TS2CG DOP will overwrite them otherwise. 
>
> ---

> ---
> **NOTE:**
> 
> A negative C0 will make Equation 1 negative for CDL0 instructing PCG to place CDL0 in the negatively curved regions, which is enhanced by a k-value of 10. Whereas a positive C0 will do the opposite for POPC, in this case. 
>
> ---

A script named **run_tut7.sh** is available in the tut7 folder. This script will generate a mixed membrane of POPC and CDL0. The membrane will be curved and CDL0 will be placed in the negatively curved regions. The script will run the TS2CG output using GROMACS. 

1. **Energy Minimization without Solvent**: Conduct a standard energy minimization, exluding solvent from the system. 
2. **Short Equilibration without Solvent**: Run a brief equilibration step without solvent.  
