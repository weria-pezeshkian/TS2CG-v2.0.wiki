## Tutorial 3: Membrane Domains

To create a membrane containing two or more distinct lipid domains, we need to modify the .tsi file. These changes can be made either manually or with a script. First, we will attempt the manual method.
Use the following command to obtain a .gro file containing all the vertices:

```
TS2CG PLM -TSfile Sphere.tsi -bilayerThickness 0  -rescalefactor 0.2   0.2   0.2 -Mashno 0
```

This time, we reduced the size of the original .tsi file using the -rescalefactor 0.2 0.2 0.2 option, while keeping the initial number of vertices with -Mashno 0. This makes it easier to manually select points.

Next, open the Upper.gro file from the pointvisualization_data folder using VMD. You'll be able to see all the vertices of the triangulated surface. To create new lipid domains, select beads in VMD by navigating to Mouse > Label > Atoms. For example, I selected vertices [48, 112, 113, 117, 124] for domain 1 and vertices [45, 74, 81, 82] for domain 2, while the rest remain in domain 0.

Afterward, open the Sphere.tsi file in a text editor and locate the lines corresponding to the selected vertices. Add the domain ID to the end of each line: assign 1 for vertices 48, 112, 113, 117, 124 and 2 for vertices 45, 74, 81, 82. Lines without a domain ID will automatically belong to domain 0.

Lastly, modify the input.str file to define the lipid composition for each domain:

```
