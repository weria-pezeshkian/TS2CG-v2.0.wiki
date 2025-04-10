## Tutorial 7: Placing Lipids Based on Favored Curvature

The files needed for the tutorial can be manually downloaded [here](https://github.com/weria-pezeshkian/TS2CG-v2.0/tree/master/Tutorials/tut7).

In this tutorial, we will create a curved lipid bilayer containing POPC and cardiolipin (CDL0), where the lipids will be placed based on their preferred curvature, bringing the output of TS2CG closer to equilibrium.
The following equation is implemented into **TS2CG DOP**, allowing us to determine lipid placement by setting values for $C_0$ and $k$: 

$e^{-k(C_1+C_2-C_0)^2}$

Here, $C_0$ represents the initial curvature, which is defined for each lipid type, while $k$ is the same for all lipid types.
For instance, it is known that cardiolipin favors negatively curved regions. By selecting a $C_0$ value for cardiolipin that makes the equation negative, TS2CG will position cardiolipin in the negatively curved areas of the membrane. A higher $k$ value further enhances the precision of lipid placement.
The lipid placement process involves three key steps:

1. Creating a point folder using **PCG**.
2. Modifying the point folder using **DOP**.
3. Building the lipid bilayer with **PCG**.

**Step 1. Create a point folder using **PCG**.**

Creating a point folder with **PCG** requires a **.str** file in the working directory. The **-WPointDir** flag in **PCG** generates the point folder. In this tutorial, we utilize a 1D Fourier shape. The provided **.str** file for this tutorial looks as follows:

```
[Lipids List]
;lipidnname ratio_up ratio_down  APL
POPC   1    1    0.64   ;Not necessary in this step but shouldn´t be removed.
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
Start by using the command below to obtain a **point** folder containing two files called **InnerBM.dat** and **OuterBM.dat** for our 1D_Fourier shape:

```
TS2CG PCG -str input.str -function analytical_shape -defout system -WPointDir 
```

**Step 2. Modify the point folder using DOP**

In this step, we aim to modify the point folder from the previous step so that PCG (in the next step) knows where to place each lipid. Modifying the point folder requires a domain_input.txt file, which is provided. However, you can also use the following command to check the expected format and try creating your own:

```
TS2CG DOP -h
```
The domain_input.txt specifies which lipids to use, their respective proportions, C0 values for each lipid, and the area per lipid. In this tutorial, a 7:3 ratio of POPC to CDL0 is used, with $C_0$ = 0 for POPC and $C_0$ = -0.5 for CDL0.

```
; domain lipid percentage c0 density
0    POPC    .7    0.0    0.64
1    CDL0    .3   -0.5    1.2
```

Now, you only need to define one more variable: $k$, which is specified using a flag in the **TS2CG DOP** command. In this tutorial, we suggest setting the initial $k$ value to 10, but we strongly recommend experimenting with other values of $k$ to better understand its impact on lipid placement.

To modify the point folder, use the following command:


```
TS2CG DOP -i domain_input.txt -ni input_DOP.str -k 10
```

This command will generate a new, updated point folder and a new **.str** file called **input_DOP.str**, which contains information about the different domains based on the **domain_input.txt** file.


**Step 3. Build a bilayer based on the modified point folder using PCG**

In this final step, you will use **PCG** as done in previous tutorials, but with the files provided by **DOP** in the last step, the modified point folder, and the **input_DOP.str** file.

Execute the following **PCG** command to build the membrane:

```
TS2CG PCG -dts point -str input_DOP.str -LLIB ./files/Martini3.LIB -defout system
```

This will generate **system.top** and **system.gro** files. The **system.top** file can be visualized using VMD or any other preferred visualization software. The cardiolipin (CDL0) lipids should now be positioned in the negatively curved regions of the membrane, as shown in the image below, where CDL0 is represented in magenta.
![tut7](https://github.com/user-attachments/assets/89f1814e-7cdd-4c72-af1c-6db62baaaf4c)

![tut7](https://github.com/user-attachments/assets/f862dc71-89d6-489c-8f53-13951899649c)
**Fig. 7.** Cardiolipin (CDL0) lipids (magenta) localized in negatively curved membrane regions

> ---
> **NOTE:**
> 
> Finding a good $C_0$ value is a matter of trial and error or more rigorous studies into the distribution of lipids in a membrane. When you move on to your own systems, test various $C_0$ and in combination with different values of $k$ until you obtain the desired outcome. Furthermore, if you wish to compare different outcomes, remember to change the name of the new **.str**, **system.gro** and **system.top** since **TS2CG DOP** will overwrite them otherwise. 
>
> ---

> ---
> **NOTE:**
> 
> A negative $C_0$ will make Equation 1 negative for CDL0, instructing **PCG** to place CDL0 in the negatively curved regions, which is enhanced by a $k$-value of 10. Conversely, a positive $C0$ will have the opposite effect for POPC in this case. 
>
> ---

A script named **run_tut7.sh** is available in the **tut7** folder. This script will generate a mixed membrane of POPC and CDL0. The membrane will be curved, and CDL0 will be placed in the negatively curved regions. The script will run the TS2CG output using GROMACS with the following steps. 

1. **Energy Minimization with Softcore Potential**: Perform a short, 50-step energy minimization using the softcore potential, applying restraints to the lipid headgroups and protein backbones. Note that this step is optional and may not be necessary for all systems.

2. **Energy Minimization without Solvent**: Conduct a standard energy minimization, excluding solvent from the system.

3. **Short Equilibration without Solvent**: Run a brief equilibration step without solvent.

