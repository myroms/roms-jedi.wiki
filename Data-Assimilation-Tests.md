<img width="824" alt="image" src="https://github.com/user-attachments/assets/aae41a4c-94b4-4007-bddc-06ad94d28337"/>

## Data Assimilation Observations

The **ROMS-JEDI** interface Unit Tests are based on the regional, coarse U.S. West Coast **`WC13`** application, used during the January 3 to January 7, 2004, data assimilation cycle. The observations include satellite SST, gridded satellite SSH from AVISO, and hydrographic observations of temperature and salinity from ARGO floats and CalCOFI cruises of the coast of Oregon and southern California.

<img width="915" alt="image" src="https://github.com/user-attachments/assets/762badd9-d905-4cdc-a130-2188f45cb0ba"/>

## Data Assimilation Convergence (Residual and Reduction)

The strategy in **ROMS-JEDI** is to configure and evaluate mainly all the data assimilation algorithms available in **OOPS**, including **Regular 3D-Var**, **3D-FGAT**, **4D-FGAT**, **3D-EnVar**, **3D-EnVar/4D-FGAT**, **Hybrid 3D-EnVar**, **Hybrid 3D-EnVar/4D-FGAT**, **LETKF**, **LETKF/Hybrid 3D-EnVar/4D-FGAT**, and **4D-VAR** family of algorithms that require the Tangent Linear Model (**TLM**) and Adjoint Model (**ADM**) time stepping kernels. In the Hybrid algorithms, the background error covariance $\boldsymbol{\rm{B}}$ is a linear combination of the climatological static $\boldsymbol{\rm{B}_s}$ and flow-dependent ensemble $\boldsymbol{\rm{B}_e}$ covariances. Here, ten ensemble members are used to evaluate $\boldsymbol{\rm{B}_e}$ with a 60 percent weight, $\boldsymbol{\rm{B} = 0.4\space\rm{B}_s + 0.6\space\rm{B}_e}$.

- In Regular **3D-Var**, primal, and dual formulations, all observations are assumed to be measured at the **middle** of the data assimilation cycle, **2004-01-05**, while still preserving their spatial locations. The **analysis** is located in the **middle** of the time window.

<img width="895" alt="image" src="https://github.com/user-attachments/assets/aabf141f-306a-42fa-bacb-56ada7b4403c">

- All observations are assessed when gathered in **3D-FGAT** and **4D-FGAT**, primal and dual formulations. The **analysis** is located at the **middle time** of the data assimilation cycle for **3D-FGAT** and at the beginning time for **4D-FGAT**. The Linear Model is the identity matrix.

<img width="895" alt="image" src="https://github.com/user-attachments/assets/ad85dc7f-e751-4da2-9d01-d559b232af68">

- In dual **4D-Var** with the **RPCG** minimization algorithm, which employs a single outer loop and 26 inner loops, the nonlinear background trajectory used to linearize the tangent linear and adjoint kernels is saved at every time step.

<img width="376" alt="image" src="https://github.com/user-attachments/assets/5531da45-7cdc-4b59-9da6-6676c9cbf1cc">

## Data Assimilation Cost Function

- In several of the **3D-Var** algorithm variants, we get the following cost function convergence over ten inner loops. Notice that the dual formulation minimizers only report the **initial** and **final** values:
<img width="898" alt="image" src="https://github.com/user-attachments/assets/5d614b42-ec2c-4249-8a20-6582a867aad3">

- In **JEDI** (**OOPS**), the dual **4D-Var** cost function values are only reported at the beginning and end of the minimization. Its values are compared against the **ROMS** native **RBL4D-Var** and yield similar **initial** and **final** nonlinear cost function values:

<img width="854" alt="image" src="https://github.com/user-attachments/assets/3355e9a4-3763-44bf-9480-d1a10012397d">

## 4D-Var Data Assimilation Results

The plots below show the **4D-Var** data increments for SSH, temperature, and salinity for a four-day data assimilation cycle from January 3 to 7, 2004. It uses the dual formulation **RPCG** minimizer for a single outer loop and 26 inner loops. It compares **ROMS** Native **RBL4D-Var** with **ROMS-JEDI** solutions using **SABER** **BUMP/NICAS** and **Diffusion** operators for background error covariance modeling.

- **SSH Increments (m)**:
<img width="924" alt="image" src="https://github.com/user-attachments/assets/ea2df8ec-1705-440e-a33e-87385b61be11">

- **Surface Potential Temperature Increments (Celsius)**:
<img width="918" alt="image" src="https://github.com/user-attachments/assets/2b703185-512b-404e-b2aa-15e6261ac8f7">

- **Surface Salinity Increments**:
<img width="918" alt="image" src="https://github.com/user-attachments/assets/860eeb5e-1c0f-4f1b-acb8-445ae135272c">

- **Potential Temperature Increments (Celsius) along 36.3N**:
<img width="930" alt="image" src="https://github.com/user-attachments/assets/36e6ca66-76e4-4682-9a7d-e4e7623ca145">

- **Salinity Increments along 36.3N**:
<img width="930" alt="image" src="https://github.com/user-attachments/assets/2736cdff-054b-4fca-b211-68913ae5d6d5">

## 3D-Var Data Assimilation Family Results

The plots below show the **3D-Var** family of data assimilation increments for surface temperature during a four-day data assimilation cycle from January 3 to 7, 2004. They also compare the **4D-Var** increments to illustrate the impact of adjoint-based data assimilation.

<img width="917" alt="image" src="https://github.com/user-attachments/assets/de4571c5-652d-432d-b7e1-5b1119c7235c">
<img width="917" alt="image" src="https://github.com/user-attachments/assets/75050402-45c6-4656-9823-a9b7fc7aa68c">
<img width="917" alt="image" src="https://github.com/user-attachments/assets/bd64fa8a-7161-49ff-8266-59bfb0b0c9f7">
<img width="917" alt="image" src="https://github.com/user-attachments/assets/98eda044-c512-4d6e-94ef-d906308f194a">
<img width="917" alt="image" src="https://github.com/user-attachments/assets/7f65bdd7-c976-40bf-98a5-090bc3bb8fa0">
<img width="917" alt="image" src="https://github.com/user-attachments/assets/ecfd2010-7413-416a-8f5b-3240ab9a1537">
<img width="917" alt="image" src="https://github.com/user-attachments/assets/56a798f0-8b39-46ef-8a52-47fbbf10935b">

