## Loading into AutoCAD

To start using SPMTool, you must:

1. Create a new DWG file, or open a saved file.

2. Execute the command *NETLOAD*, go to the SPMTool folder created in [installation](https://github.com/andrefmello91/SPMTool/wiki/Installation) and choose the file *SPMTool.dll*.

Every time that you start AutoCAD, you need to do those steps to use SPMTool.

Thus, the *SPMTool tab* will be loaded into AutoCAD. All the commands are shown below.

## Commands

<p align="center">
  <b>SPMTool tab</b>
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/51205289/153724513-6d56810d-7815-41ec-9711-ebd26f353cbe.png" />
</p>

All the commands are separated by the blocks: [**Model**](#model-block), [**Concrete**](#concrete-block), [**Analysis**](#analysis-block), [**View**](#view-block), [**Results**](#results-block) and [**Settings**](#settings-block).

### Model Block

* **Add Stringer**: create a stringer connecting two points, the same way of creating a line. After adding, the external (red) and internal (blue) nodes are automatically inserted.

* **Add panel**: create a panel by selecting its four vertices (red nodes).

* **Edit stringers**: open a window (below) for editing one or more stringers' geometry and reinforcement. If you want to only apply one of those properties and leave the other unchanged, just uncheck this property in the checkbox at the bottom of the window. For example, this is useful to apply the same reinforcement in stringers with distinct geometries, previously set.

<p align="center">
  <b>Edit stringers window</b>
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/51205289/153687057-d704a669-0658-41e5-a7fb-2698a5194b28.png" />
</p>

* **Edit panels**: open a window (below) for editing one or more panels' geometry and reinforcement. The operation is equivalent to the previous command.

<p align="center">
  <b>Edit panels window</b>
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/51205289/153687624-77f193bf-b38a-4213-85ca-a6a2bf00e4b1.png" />
</p>

* **Copy element properties**: copies the properties (geometry, reinforcement or both) from an element (stringer or panel) to a set of other elements of the same type.

* **Divide stringer**: divides a stringer into a number of new stringers **[Will be added in a future version]**.

* **Divide panel**: divides a panel into a number of new panels **[Will be added in a future version]**.

* **Constraints**: applies displacement restriction (X, Y, or both directions) to an external (red) node.

* **Forces**: applies forces, in X, Y or both directions, to an external (red) node.

After finishing the drawing, the model will look like this:

<p align="center">
  <b>Deep beam model made in SPMTool</b>
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/51205289/153688534-4eed27f6-0aea-408c-a63b-ca2dddbfefab.png" width="500" />
</p>

* **Element data**: print the data of an element (node, stringer, panel, support or force). You can hover the pointer in an element to show this information in a tooltip as well.

For example, node 3:

`Node 3`

`Position: (1000.00 mm, 0.00 mm)`

`DoFIndex: 4 - 5`

`Displacements:`

`ux = 0.1 mm`

`uy = -0.35 mm`

* **Update elements**: updates the numbering of all the elements in the drawing and prints the number of nodes, stringers and panels. There is no need to execute this command unless you want to check the number of elements. Their number is updated automatically.

### Concrete Block

* **Parameters**: set concrete parameters and constitutive model. The auxiliary parameters can be calculated automatically according to a chosen model or customized.

The steel parameters are set individually to each element, so that using more than one type of steel is possible.

<p align="center">
  <b>Concrete parameters window</b>
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/51205289/153688036-ef9fbc41-dddb-4052-a1ef-45a286956352.png" />
</p>

### Analysis Block

After finishing the model and setting the geometries and reinforcements of each element, you can execute:

* **Linear analysis**: only the geometries of each element are needed here. It runs an elastic analysis. Useful for the reinforcement design. The results will be plotted in the model, such as the stringer forces, panel shear and principal stresses and the displaced model.

* **Nonlinear analysis**: execute a nonlinear analysis. You will need to select a node to monitor displacements and other elements (optional) for generating data. The applied forces are divided in steps. The analysis stops if the full applied load is reached or if the convergence is not reached in a load step. This will plot the stringer forces, panel shear and principal stresses, the displaced model and the crack openings. A window will open to follow the load-displacement curve, where you can see in the graph when an element cracks, yields or crushes; by clicking on *Export* button, the data of the monitored elements will be saved in *csv* files in the same location of the working file.
    
* **Simulation**: execute a nonlinear analysis until the failure of the model. The analysis will stop only when the convergence is not reached in a load step.

<p align="center">
  <b>Stringer forces and panel shear stresses</b>
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/51205289/153688851-2a9cfbb4-0107-4585-a1a5-14903f110e69.png" width="500" />
</p>

<p align="center">
  <b>Panel/concrete principal stresses and the displaced model</b>
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/51205289/153688786-11f9a10d-a99b-402c-b534-9c623aa668ce.png" width="500" />
</p>

<p align="center">
  <b>Crack openings</b>
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/51205289/153689540-2ae1e00d-6d0f-4d5d-8cb1-41413e52398d.png" width="500" />
</p>

<p align="center">
  <b>Load factor x displacement plot</b>
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/51205289/153689584-99b13f77-66ff-4e32-be2e-883e45c28b1c.png" width="500" />
</p>

### View Block

Toggle view for nodes, stringers, panels, forces and supports.

### Results Block

Similar to the *view commands*. Toggle visualization of the results (after running an analysis).

### Settings Block

* **Units**: change units of dimensions, forces and stresses. For now, use the default units: mm, kN and MPa **[Will be added in a future version]**.

<p align="center">
  <b>Units window</b>
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/51205289/153725460-682bd1d0-f87e-40ea-b7bf-ac080dd0acf1.png" width="400" />
</p>

* **Analysis**: change the nonlinear analysis parameters (number of steps, convergence tolerances, maximum iterations and the nonlinear solver). **The default parameters (shown in the figure below) are recommended. Change only if you know what you are doing.**

<p align="center">
  <b>Analysis settings window</b>
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/51205289/153725056-0057fb4a-0102-4b71-859a-2854495d7a86.png" width="350" />
</p>

* **Display**: change display settings: drawing and text scales and the displacement magnifier factor (multiplies the displacements for drawing the displaced model).

<p align="center">
  <b>Display settings window</b>
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/51205289/153725538-caf174dd-5bc5-486b-8848-f4d0630a0634.png" width="350" />
</p>

* **Info**: shows SPMTool information.