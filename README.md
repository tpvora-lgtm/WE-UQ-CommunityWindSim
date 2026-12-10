<a id="advancedCFD"></a>

# Community level wind simulation: WE-UQ coupled with BRAILS++

**Tanmay Vora, Jieling Jiang, Abiy F. Melaku, Seymour Spence, Ann Jeffers, Frank McKenna**

## Introduction

CommunityWindSim provides a workflow for simulating wind flow within a community of buildings, defined by those buildings within the region of interest. This workflow has been integrated into [WE-UQ](https://github.com/NHERI-SimCenter/WE-UQ/tree/master) and can be run using its GUI. Additionally, the workflow can be run by the user executing the [Python script](https://github.com/tpvora-lgtm/WE-UQ-CommunityWindSim/tree/main/src/CommunityWindSim) that orchestrates the full pre-processing chain required for a computational fluid dynamics (CFD) simulation of urban wind flow.

Specifically, the script performs the following **two** steps:

1. Building footprints for the community of interest and its surrounding region are first generated using BRAILS++.
2. Using user-provided inputs defining the parameters of the computational simulation, specifically the computational domain, boundary conditions, and turbulence modeling, the script finishes by generating all the input files required for an OpenFOAM CFD simulation.

Once the input files have been generated, the user can run the wind simulation in OpenFOAM and finally view the results in ParaView. The following modules are required to use this framework:

1. Python 3
2. [BRAILS++](https://nheri-simcenter.github.io/BrailsPlusPlus/rst-doc/install.html)
3. OpenFOAM v10
4. ParaView
5. trimesh, geopandas, and shapely
6. [TINF](https://nheri-simcenter.github.io/TinF-Documentation/building.html)

<a id="fig-advanced-cfd-1"></a>

<p align="center">
  <img src="figures/Picture1.png" alt="The WE-UQ and BRAILS++ integration workflow." width="75%">
</p>

<p align="center">
  The WE-UQ and BRAILS++ integration workflow.
</p>

## Running with WE-UQ

The desktop application of WE-UQ is available [here](https://www.designsafe-ci.org/data/browser/tapis/designsafe.storage.community/SimCenter%2FSoftware%2FWE_UQ). Documentation and installation instructions are provided [here](https://nheri-simcenter.github.io/WE-UQ-Documentation/).

The case folder entry specifies the name of the OpenFOAM case folder. Wind direction is the angle (in degrees) measured from the West-to-East direction, and the number of processors is required to run the simulation in parallel.

The inputs to the WE-UQ GUI consist of three parts:

### 1. Geographic Extent

The total region is defined by a center point and bounding radius. The region of interest (ROI) is defined by a bounding box with minimum and maximum latitudes and longitudes.

<a id="fig-f2"></a>

<p align="center">
  <img src="figures/GeogExtent.png" alt="Geographic extent settings in the WE-UQ GUI." width="75%">
</p>

### 2. Footprint Scraper

Three footprint scrapers are available: USA, MS, and OSM. Default height represents the height of a building whose information is missing.

<a id="fig-f3"></a>

<p align="center">
  <img src="figures/BRAILS++.png" alt="BRAILS++ footprint scraper settings." width="75%">
</p>

### 3. CFD Parameters

The Boundary Mesh Cell Size represents the size of the cells in the background mesh (`blockMesh`). Refinement levels are relative to this cell size, and the number of cells between layers defines the minimum number of cells between two levels.

CFD parameters are further divided into four subparts:

#### a. Domain Extents

These represent the distance of the boundaries from the nearest building in terms of the maximum height of the buildings (Hmax).

<a id="fig-f4"></a>

<p align="center">
  <img src="figures/CD1.png" alt="Computational domain extent settings." width="75%">
</p>

#### b. Regional Refinement

This widget allows users to define refinement levels inside the domain to resolve the flow field with more accuracy near the buildings. Each region is defined as a box, and each level leads to a twofold decrease in the cell size from the previous level. For example, the level 1 cell size is the background cell size divided by 2, and the level 2 cell size is the level 1 cell size divided by 2, and so forth.

<a id="fig-f5"></a>

<p align="center">
  <img src="figures/CD2.png" alt="Regional mesh refinement settings." width="75%">
</p>

#### c. Boundary Conditions

The boundary condition for each boundary patch must be defined along with the turbulence framework and its corresponding submodel. To use a turbulent inflow at the inlet, a CSV file must be provided. An example CSV file can be found [here](https://github.com/tpvora-lgtm/WE-UQ-CommunityWindSim/blob/main/src/CommunityWindSim/wind_profile.csv).

The parameters Uref, Href, and z0 are used to calibrate the mean logarithmic inlet velocity.

<a id="fig-f6"></a>

<p align="center">
  <img src="figures/CD3.png" alt="Boundary condition and turbulence model settings." width="75%">
</p>

#### d. Control Dictionary

In this widget, solver and time parameters are required. Additionally, multiple section planes and profile lines for storing the time histories of variables can be defined.

<a id="fig-f7"></a>

<p align="center">
  <img src="figures/CD4.png" alt="Control dictionary settings, including solver, time parameters, and sampling locations." width="75%">
</p>

## Running the Python Script on Its Own

The Python script in `src/CommunityWindSim` can alternatively run without the WE-UQ GUI. An example input JSON file and TINF CSV file are provided in the directory to illustrate the inputs to the script.

Before running the script, install the required packages using the following commands:

```bash
pip install git+https://github.com/NHERI-SimCenter/BrailsPlusPlus
pip install geopandas shapely pyproj trimesh rtree mapbox-earcut
```

The script can then run using the following command:

```bash
python community_wind_simulation.py input.json
```

## OpenFOAM Simulation

Both methods above produce two GeoJSON files and an OpenFOAM case folder, as shown below. The simulation can be run using the following commands.

<a id="fig-f8"></a>

<p align="center">
  <img src="figures/POut.png" alt="Generated GeoJSON files and OpenFOAM case folder." width="75%">
</p>

### 1. In Serial

```bash
blockMesh
surfaceFeatures
snappyHexMesh -overwrite
```

Run one of the following commands, depending on the chosen solver:

```bash
simpleFoam
```

or:

```bash
pimpleFoam
```

or:

```bash
pisoFoam
```

### 2. In Parallel

```bash
blockMesh
surfaceFeatures
decomposePar
mpirun -np {number of processors chosen} snappyHexMesh -overwrite -parallel > log.snappy
reconstructParMesh -constant
decomposePar -force
```

Run one of the following commands, depending on the chosen solver:

```bash
mpirun -np {number of processors chosen} simpleFoam -parallel > log &
```

or:

```bash
mpirun -np {number of processors chosen} pimpleFoam -parallel > log &
```

or:

```bash
mpirun -np {number of processors chosen} pisoFoam -parallel > log &
```

## Example

This example provides a step-by-step guide for performing a community-level wind simulation using the CommunityWindSim framework. The `input.json` file for this example is shown here.

<a id="fig-ex1"></a>

<p align="center">
  <img src="figures/inputEx.png" alt="Example input.json configuration." width="75%">
</p>

### Target Region for the Simulation

The total region is selected as a circle of radius 200 m with the center coordinate (34.187958, -118.141656), which represents an area in Altadena. The region of interest is the bounding box represented by the (`min_lat`, `min_lon`) and (`max_lat`, `max_lon`) coordinates. The wind direction is chosen to be South-West (225°).

<a id="fig-ex2"></a>

<p align="center">
  <img src="figures/ActRegion.png" alt="Selected total region and region of interest in Altadena." width="75%">
</p>

### Computational Domain and Mesh

The domain extents are determined according to the COST 732 Best Practice Guidelines (Franke et al., 2007).[^Franke2007] Hmax is the maximum height of the set of buildings.

<a id="fig-ex3"></a>

<p align="center">
  <img src="figures/Extent.png" alt="Computational domain extents for the example." width="75%">
</p>

Three mesh refinement regions are defined as shown in the figure. The background mesh size of 14 m was chosen to keep the number of cells small for this example. The surrounding buildings are resolved with a refinement level of 4, and the ROI buildings are resolved with a refinement level of 5.

<a id="fig-ex4"></a>

<p align="center">
  <img src="figures/Mesh.png" alt="Mesh and refinement regions around the surrounding and ROI buildings." width="75%">
</p>

### Boundary Conditions

A turbulent inflow is applied at the inlet of the domain, side boundaries are assumed as slip, ground boundaries are assumed as smooth, and buildings are assumed as rough walls.

### Simulation Parameters

A PIMPLE-based algorithm is used to solve the Navier–Stokes equations using an unsteady Reynolds-averaged Navier–Stokes (URANS) formulation with a k–ω SST model. The timestep is adjusted according to the maximum Courant number of 2. A profile line and a section plane are chosen to store data at every time instant and are shown below.

<a id="fig-ex5"></a>

<p align="center">
  <img src="figures/PrPl.png" alt="Profile line and section plane used for sampling simulation data." width="75%">
</p>

### Results

The simulation results inside the domain on a plane 2 m above the ground for various time instants are shown below:

<a id="fig-ex6"></a>

<p align="center">
  <img src="figures/Res1.png" alt="Simulation results on a plane 2 m above the ground at various time instants." width="75%">
</p>

The simulation result animation on the defined section plane is shown here:

<a id="fig-ex7"></a>

<p align="center">
  <img src="figures/AnimPlane.gif" alt="Animation of simulation results on the defined section plane." width="75%">
</p>

Mean profiles along the line described above are presented here:

<a id="fig-ex8"></a>

<p align="center">
  <img src="figures/Res3.png" alt="First mean-profile result along the sampling line." width="75%">
</p>

<a id="fig-ex9"></a>

<p align="center">
  <img src="figures/Res4.png" alt="Second mean-profile result along the sampling line." width="75%">
</p>

<a id="fig-ex10"></a>

<p align="center">
  <img src="figures/Res5.png" alt="Third mean-profile result along the sampling line." width="75%">
</p>

## Manipulating the OpenFOAM Files for Miscellaneous Simulations

The above workflow produces an OpenFOAM workflow specifically for atmospheric boundary layer (ABL) flow in an urban environment. The same workflow can be used for other types of wind simulations, such as wind flow in a wind tunnel or wind flow over user-defined structures (any geometry).

Here is a breakdown of the parameters and files that can be modified to run other kinds of wind simulations.

### Domain Extents and Boundaries

The `blockMeshDict` file contains the details of the domain extents, the number of cells in each direction, and the boundary type. Users can change the vertices of the domain as desired, as well as the number of cells in each direction in the `blocks` section of the file.

The boundary patches can be modified in the `boundary` section. If the user wishes to define faces other than sides as cyclic, they can change the type to `cyclic` and add another argument, `neighbourPatch`, specifying the patch it is cyclic with.

If the user wishes to make another patch a wall other than the ground, they can change the type from `patch` to `wall`. Make sure to also change the boundary conditions in the `case/0/field` variable files.

Additionally, users can add more blocks and define different mesh grading in all directions.

### User-Defined Obstacles

If the user wants to define the geometry of the obstacles, they need to provide the STL files and move them to the `case/constant/triSurface` folder.

The user needs to modify the `surfaceFeaturesDict` and `snappyHexMeshDict` files. They need to remove the `ROI.stl` and `Surrounding.stl` files and put in the name of the user-defined STL file and the user-defined region name.

The user can also modify the `snappyHexMeshDict` file to change the extent of refinement regions and add more regions if required. Additionally, the level of refinement can be changed.

The user is also required to modify the boundary conditions in the field variables in the `case/0` folder. The region of obstacles needs to be added in the `boundaryField` section.

### User-Defined Initialization and Inflow

The workflow provides options between a logarithmic wind profile and a TINF wind profile. However, if the user requires a different wind profile, they can modify the `case/0/U`, `k`, and `epsilon` files for Reynolds-averaged Navier–Stokes (RANS) simulations and the `case/0/U` file for large eddy simulation (LES).

In the `boundaryField` section, at the inlet, the user can input the profile of choice. If OpenFOAM v10 has standard profiles available, the user can visit the website and apply the condition as shown there.

Alternatively, the user can assign the value of a variable at each face of the inlet boundary. This can be done in the following way:

1. In the case folder, after creating the mesh with `blockMesh` and `snappyHexMesh`, run the following command to get the coordinates of each face at the boundary and each cell in the domain:

   ```bash
   postProcess -func writeCellCentres
   ```

   The coordinates are saved in the files `C`, `Cx`, `Cy`, and `Cz` inside the `case/0` folder.

2. Extract the y and z coordinates for the inlet face, and then calculate the variables at each of those coordinates using a Python or MATLAB script.

3. Use the following format in the inlet patch of the `boundaryField` section of a field variable:

   ```text
   type     fixedValue;

   value    nonuniform List<scalar or vector>
   Number of inlet faces
   (
       Values (if vector then (value1 value2 value3))
   );
   ```

A similar procedure can be used to input a user-defined initial profile inside the domain. The change would be made in the `internalField` section. Instead of a uniform value, a nonuniform value would have to be described. All three coordinates would be required to calculate the profile values.

### Mapping Fields

It is common to run a coarser or a RANS simulation before running an LES simulation to initialize the variables for faster convergence. A `mapFieldsDict` file is required to do that. An example of such a file is shown in the [figure below](#fig-advanced-cfd-7).

The user can modify the dictionary according to the requirements. The user can then map fields from one folder to another using the following command:

```bash
mapFields path_to_source_folder -sourceTime -latestTime
```

For more options, run:

```bash
mapFields -help
```

<a id="fig-advanced-cfd-7"></a>

<p align="center">
  <img src="figures/Picture7.png" alt="An example of the mapFieldsDict file." width="50%">
</p>

<p align="center">
  An example of the mapFieldsDict file.
</p>

### Turbulence Modeling and Wall Functions

If the user wishes to use different models, such as detached eddy simulation (DES), RANS, or LES dynamic Smagorinsky, then they would need to modify the `turbulenceProperties` file and add or remove field variables depending on the needs of the model. Usage instructions for other turbulence models can be found in the OpenFOAM documentation.

The workflow described above uses standard ABL wall functions. However, different wall functions can be used if needed. The `nut`, `k`, and `epsilon` files must be modified to implement the wall function. The modification needs to be made at the wall boundaries in the `boundaryField` section.

## References

[^Franke2007]: Franke, J., Hellsten, A., Schlünzen, K. H., and Carissimo, B., 2007. *COST Action 732: Best practice guideline for the CFD simulation of flows in the urban environment.*

- **Spalding1974:** B. E. Launder and D. B. Spalding. *Computer Methods in Applied Mechanics and Engineering*, 3(2):269–289, 1974.
- **Smagorinsky1963:** Smagorinsky, J. General Circulation Experiments with the Primitive Equations I: the Basic Experiment. *Monthly Weather Review*, 91(3):99–164, 1963.
