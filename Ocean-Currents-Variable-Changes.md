<img width="824" alt="image" src="https://github.com/user-attachments/assets/7b6ff6e5-bc8d-4b97-a49e-46d5472456bd">

**ROMS** uses an Arakawa staggered **C**-grid for horizontal current components (**u**, **v**), where **u**-velocities are evaluated on the east-west faces of the grid cells and **v**-velocities are discretized on the north-south faces, as shown below. The **w**-velocity component is also vertically staggered at the top and bottom of the grid cell faces. **ROMS** is discretized on a terrain-following orthogonal curvilinear grid, so the grid rotation must be considered when evaluating vector and tensor quantities. The staggering of state variables is solely done for numerical accuracy and to suppress spurious modes.

## De-Staggering

The **JEDI** generic building blocks are based on **ATLAS `FunctionSpace`** objects, which are defined in the **A**-grid. These objects evaluate all variables at the center of the grid cell. Therefore, there is a need to perform variable changes in the data assimilation control vector. In **ROMS-JEDI**, the ocean velocities are de-staggered from the **C**-grid to the **A**-grid and then converted back from the **A**-Grid to the **C**-Grid when computing the analysis state vector.

<img width="927" alt="image" src="https://github.com/user-attachments/assets/965e9e88-688f-4010-ad43-81c8fe58df0c">

## Linear Variable Changes

In adjoint-based data assimilation algorithms, like **4D-Var**, the **C**-grid to **A**-grid variables changes and vice versa need to be applied to the tangent linear (**TLM**) and adjoint (**ADM**) kernels in the **`roms_linearModel_mod.F90`** module, as specified below:

<img width="937" alt="image" src="https://github.com/user-attachments/assets/a4cb468d-dcc6-4a4c-b392-d8541656e842">
