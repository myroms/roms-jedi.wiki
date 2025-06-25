<img width="824" alt="image" src="https://github.com/user-attachments/assets/004cfe4b-103b-4269-826c-9779b3408cb0" />

**ROMS** uses an Arakawa staggered **C**-grid for horizontal current components (**u**, **v**), where **u**-velocities are evaluated on the east-west faces of the grid cells and **v**-velocities are discretized on the north-south faces, as shown below. The **w**-velocity component is also vertically staggered at the top and bottom of the grid cell faces. **ROMS** is discretized on a terrain-following orthogonal curvilinear grid, so the grid rotation must be considered when evaluating vector and tensor quantities. The staggering of state variables is solely done for numerical accuracy and to suppress spurious modes.

## De-Staggering

The **JEDI** generic building blocks are based on **ATLAS `FunctionSpace`** objects, which are defined in the **A**-grid. These objects evaluate all variables at the center of the grid cell. Therefore, there is a need to perform variable changes in the data assimilation control vector. In **ROMS-JEDI**, the ocean velocities are de-staggered from the **C**-grid to the **A**-grid and then converted back from the **A**-Grid to the **C**-Grid when computing the analysis state vector.

<img width="927" alt="image" src="https://github.com/user-attachments/assets/f50e4b51-3a8a-4293-810b-2e7760e89744" />

## Linear Variable Changes

In adjoint-based data assimilation algorithms, like **4D-Var**, the **C**-grid to **A**-grid variables changes and vice versa need to be applied to the tangent linear (**TLM**) and adjoint (**ADM**) kernels in the **`roms_linearModel_mod.F90`** module, as specified below:

<img width="937" alt="image" src="https://github.com/user-attachments/assets/75218326-3347-4195-9ba4-0bfa2428b898" />
