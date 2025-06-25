<img width="824" alt="image" src="https://github.com/user-attachments/assets/df57238b-227e-4dd0-938d-31c1042095a0" />

## Data Assimilation Observations

The **ROMS-JEDI** interface Unit Tests are based on the regional, coarse U.S. West Coast **`WC13`** application used from 3 to 7 January 2004 data assimilation cycle. The observations include satellite SST, gridded satellite SSH from AVISO, and hydrographic observations of temperature and salinity from ARGO floats and CalCOFI cruises of the coast of Oregon and southern California.
  
<img width="915" alt="image" src="https://github.com/user-attachments/assets/223e1f7e-8ce8-431f-a392-69d27a0edbfa">

## Data Assimilation Convergence (Residual and Reduction)

The strategy in **ROMS-JEDI** is to configure and evaluate mainly all the data assimilation algorithms available in **OOPS**, including **Regular 3D-Var**, **3D-FGAT**, **4D-FGAT**, **3D-EnVar**, **3D-EnVar/4D-FGAT**, **Hybrid 3D-EnVar**, **Hybrid 3D-EnVar/4D-FGAT**, **LETKF**, **LETKF/Hybrid 3D-EnVar/4D-FGAT**, and **4D-VAR** family of algorithms that require the Tangent Linear Model (**TLM**) and Adjoint Model (**ADM**) time stepping kernels. In the Hybrid algorithms, the background error covariance $\boldsymbol{\rm{B}}$ is a linear combination of the climatological static $\boldsymbol{\rm{B}_s}$ and flow-dependent ensemble $\boldsymbol{\rm{B}_e}$ covariances. Here, ten ensemble members are used to evaluate $\boldsymbol{\rm{B}_e}$ with a 60 percent weight, $\boldsymbol{\rm{B} = 0.4\space\rm{B}_s + 0.6\space\rm{B}_e}$.

- In Regular **3D-Var**, primal, and dual formulation, all observations are assumed to be measured in the **middle** of the data assimilation cycle, **2004-01-05**, but still preserve the spatial locations. The **analysis** is in the **middle** of the time window.

<img width="895" alt="image" src="https://github.com/user-attachments/assets/3e1a9e84-3a82-4c84-817b-58a6f57fbfd8">

- All observations are assessed when gathered in **3D-FGAT** and **4D-FGAT**, primal and dual formulations. The **analysis** is at the **middle time** of the data assimilation cycle for **3D-FGAT** and the beginning time for **4D-FGAT**. The Linear Model is the identity matrix.

<img width="895" alt="image" src="https://github.com/user-attachments/assets/fecf162f-78c2-465c-976d-0b710abe9551">

- In dual **4D-Var** with the **RPCG** minimization algorithm for a single outer loop and 26 inner loops, the nonlinear background trajectory to linearize the tangent linear and adjoint kernels is saved at every timestep.

<img width="376" alt="image" src="https://github.com/user-attachments/assets/bf83b97a-46ca-48a7-97b2-f82aae10e6ad">

## Data Assimilation Cost Function

- In several of the **3D-Var** algorithm variants, we get the following cost function convergence over ten inner loops. Notice that the dual formulation minimizers only report the **initial** and **final** values:
<img width="898" alt="image" src="https://github.com/user-attachments/assets/d1c8da32-ecc9-4ec5-9a16-58e6bda93c2a">

- In **JEDI** (**OOPS**), the dual **4D-Var** cost function values are only reported at the beginning and end of the minimization. Its values are compared against the **ROMS** native **RBL4D-Var** and yield similar **initial** and **final** nonlinear cost function values:

<img width="854" alt="image" src="https://github.com/user-attachments/assets/ed120d32-0159-435d-928e-98f8797424a3">

## 4D-Var Data Assimilation Results

The plots below show the **4D-Var** data increments for SSH, temperature, and salinity for a four-day data assimilation cycle from 3 to 7 January 2004. It uses the dual formulation **RPCG** minimizer for a single outer loop and 26 inner loops. It compares **ROMS** Native **RBL4D-Var** with **ROMS-JEDI** solutions with **SABER** **BUMP/NICAS** and **Diffusion** operators for background error covariance modeling.

- **SSH Increments (m)**:
<img width="924" alt="image" src="https://github.com/user-attachments/assets/3a256bce-b1f9-47d8-952b-2acb21e32761">

- **Surface Potential Temperature Increments (Celsius)**:
<img width="918" alt="image" src="https://github.com/user-attachments/assets/51cffa15-7785-488d-bdaf-92490a792914">

- **Surface Salinity Increments**:
<img width="918" alt="image" src="https://github.com/user-attachments/assets/ae5d72a5-6fcc-4785-a74e-62192710374f">

- **Potential Temperature Increments (Celsius) along 36.3N**:
<img width="930" alt="image" src="https://github.com/user-attachments/assets/f94b35dd-c800-4f59-bd50-2becb04111c2">

- **Salinity Increments along 36.3N**:
<img width="932" alt="image" src="https://github.com/user-attachments/assets/a899eaa3-9f38-4f0d-94e8-39060bf95568">

## 3D-Var Data Assimilation Family Results

The plots below show the **3D-Var** family of data assimilation increments for surface temperature for a four-day data assimilation cycle from 3 to 7 January 2004. They also compare the **4D-Var** increments to illustrate the impact of adjoint-based data assimilation.

<img width="918" alt="image" src="https://github.com/user-attachments/assets/10751b8a-6bf7-47d0-8b8c-21c537e8f66e">
<img width="917" alt="image" src="https://github.com/user-attachments/assets/1f5656ce-341c-4056-b221-c5df605d6279">
<img width="917" alt="image" src="https://github.com/user-attachments/assets/f532eeda-9101-4fb7-9026-71fd721aa4a0">
<img width="916" alt="image" src="https://github.com/user-attachments/assets/06904022-24fa-4309-9886-6b621194a958">
<img width="917" alt="image" src="https://github.com/user-attachments/assets/f296462a-8770-444c-9f0a-9421ad3d2e62">
<img width="917" alt="image" src="https://github.com/user-attachments/assets/a052431e-5098-479a-a427-cb3b66e7e0a7">
<img width="917" alt="image" src="https://github.com/user-attachments/assets/82f0a973-86c2-4870-a3c8-93581c0f19df">

