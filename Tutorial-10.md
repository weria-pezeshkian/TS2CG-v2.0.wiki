## Tutorial 10: Simulating a Membrane

The files needed for the tutorial can be manually downloaded [here](https://github.com/weria-pezeshkian/TS2CG-v2.0/tree/master/Tutorials/tut10).

In this tutorial, we will solvate the 1D Fourier-shaped POPC bilayer obtained from Tutorial 6 after vacuum equilibration using the **SOL** tool and then run the solvated system with GROMACS. For this, you will need the **eq_v.gro** and **system.top** files from Tutorial 6.

Note: Before solvation, always verify that the box size matches your requirements.
To perform solvation, execute the following command:

```
TS2CG SOL -in eq_v.gro -tem ./files/water.gro -o SOL.gro -Rcutoff 0.32
```
This command generates two output files:
* **SOL.gro**: The solvated structure file.
* **info.text**: Details the number of water beads to add to the topology file.
After this step, the system is ready for further simulation or analysis.

A script named **run_tut10_1.sh** is provided to automate the solvation of the 1D Fourier-shaped POPC membrane and the subsequent simulations using GROMACS. The script follows these steps:
1. Standard energy minimization
2. Equilibration (with lipid head groups restrained)
3. Production run

![tut10-1](https://github.com/user-attachments/assets/c97ad466-1df6-4403-a7ac-23e0b0edc805)
**Fig. 10-1.** Solvated 1D Fourier-shaped POPC membrane using TS2CG (left), and after simulation using GROMACS (right). Visualized with VMD.

Upon completing the production run, you will observe that the system transitions into a flat bilayer, as expected. This is where introducing a “Wall,” as discussed in the second part of Tutorial 6, becomes useful.


To proceed, use **SOL** again to solvate the equilibrated (in vacuum) 1D Fourier-shaped POPC bilayer with a wall. You will need the **eq_v.gro**, **system_2.top**, and **Wall.itp** files from the second part of Tutorial 6. After solvation, simulate the system using GROMACS, following the same steps as above. For the energy minimization and equilibration steps, the wall beads should be restrained.


![tut10-2-freez](https://github.com/user-attachments/assets/97d54cb9-ebae-48c5-b803-10833f33aaea)
**Fig. 10-2.** Solvated 1D Fourier-shaped POPC membrane with a wall using TS2CG (left), and after simulation using GROMACS (right). Visualized with VMD.