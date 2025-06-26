<img width="824" alt="image" src="https://github.com/user-attachments/assets/7b6ff6e5-bc8d-4b97-a49e-46d5472456bd">

## Description

A single-observation data assimilation test case helps assess tunable parameters and algorithm options. In particular, a single temperature and salinty observation is used to evaluate the horizontal momentum variable changes in the **4D-Var** algorithms.

**ROMS** uses an Arakawa staggered **C**-grid for horizontal current components (**u**, **v**), where **u**-velocities are evaluated on the **east-west** faces of the grid cells and **v**-velocities are discretized on the **north-south** faces, as shown below. The **w**-velocity component is also vertically staggered at the **top** and **bottom** of the grid cell faces. **ROMS** is discretized on a terrain-following orthogonal curvilinear grid, so the grid rotation must be considered when evaluating vector and tensor quantities. The staggering of state variables is solely done for numerical accuracy and to suppress spurious modes.

|   C-grid (i,j,k)          |    A-grid (i,j,k)        |
:--------------------------:|:-------------------------:
|<img width="400" alt="image" src="https://github.com/user-attachments/assets/5c2c4c69-fa10-485b-8bd3-fa210bc39118"> | <img width="400" alt="image" src="https://github.com/user-attachments/assets/334d1b16-d756-4c90-9221-330adff4ba52"> |

The **OOPS** generic building blocks are based on **ATLAS `FunctionSpace objects`**, which are defined in the **A**-grid. These objects evaluate all variables at the **center** of the grid cell. Therefore, there is a need to perform variable changes in the data assimilation control vector. In **ROMS-JEDI**, the ocean velocities are de-staggered from the **C**-grid to the **A**-grid and then converted back from the **A**-grid to the **C**-grid when computing the analysis state vector. This conversion required extensive testing because it involved the tangent linear and adjoint kernel transformations. Thus, a single observation **4D-Var** test with the default **WC13** application is convenient for evaluating such variable changes. Please refer to the following documentation for technical details: [https://github.com/JCSDA-internal/roms-jedi/wiki/Ocean-Currents-Variable-Changes](https://github.com/JCSDA-internal/roms-jedi/wiki/Ocean-Currents-Variable-Changes).

The figures below display the **WC13** bathymetry, indicating the locations of single temperature and salinity observations, as well as the results of **east-west** vertical cross sections. It also shows that values of the curvilinear rotation angle (radians) resulting in **`cos(Angler)`** nearly unity and **`sin(Angler)`** small of the order $10^{-3}$.

|   WC13 Bathymetry         |   WC13 Curvilinear angle |
:--------------------------:|:-------------------------:
|<img width="440" alt="image" src="https://github.com/user-attachments/assets/9409bb3a-4457-4333-8dd4-4adfbcf858a2"> | <img width="400" alt="image" src="https://github.com/user-attachments/assets/01664346-b2fd-4c9a-815d-a75e93f28752"> |

The **observation parameters** are as follows:

| Description        | Potential Temperature | Salinity        |
|-------------------------|------------------|-----------------|
| **Longitude**           | -128.292         | -128.292        |
| **Latitude**            | 37.918           | 37.918          |
| **Depth**               | -104.8667 m      | -104.8667 m     |
| **Value**               | 9.31533 Celsius  | 32.9124         |
| **Observation Error**   | 0.5695395        | 0.2246985       |
| **Prior (`hofx0`)**     | 10.64333 Celsius | 32.70773        |
| **Innovation (`ombg`)** | -1.328002        | 0.2246649       |

## New Results

The figures below illustrate the effects of linear variable changes on ocean horizontal velocity components, **u** and **v**. It includes the following configuration choices using native **ROMS `RBL4D-Var`** and **ROMS-JEDI `4D-Var`** algorithms: 

- **Zero** nonlinear model background trajectory in the linearization of the tangent linear (**TLM**) and adjoint (**ADM**) kernels. If a non-zero background trajectory is used, the nonlinear state vector used in the linearization of the **TLM** and **ADM** is time interpolated between **2**-hour snapshots.
- **SABER `BUMP/NICAS`** or **`diffusion`** operators to model background error covariance (**B**) influence. **ROMS** native **4D-Var** algorithms use horizontal and vertical diffusion operators to model **B**. The vertical diffusion operator is not yet available in **SABER**. Still, it is approximated by specifying the number of vertical levels of influence, which gives arbitrary vertical scales in terrain-following vertical coordinates. Notice that in the results below, the spreading of **B** in **BUMP/NICAS** is less than that of the **diffusion** operator.
- Horizontal and vertical decorrelation values in terms of **Gaussian** length scales (**L**) and its associated **Gaspari-Cohl** radius (**c**) or half-radius (**c/2**) definitions. The documentation in **BUMP** about the **Gaspari-Cohn** scale is not precise. For isotropic correlations, both scales are related as $\boldsymbol{\rm{L = c \space\sqrt{0.3}}}$. Please check the information about these [correlation scales](https://github.com/JCSDA-internal/roms-jedi/wiki/SABER-Error-Covariance-Correlation-Scales).
- Choice of **summation** when the adjoint variable changes from **C** to **A** is applied in **`roms2jedi_inc`** routine of **`roms_linearModel_mod.F`** module:
  ```f90
    CALL vector_c_to_a_ad (geom, Uc, Vc, Ua, Va)
  
    OCEAN%ad_u(:,:,:,ADindex) = Uc                                     Case 1: no summation
    OCEAN%ad_v(:,:,:,ADindex) = Vc
  or
    OCEAN%ad_u(:,:,:,ADindex) = OCEAN%ad_u(:,:,:,ADindex) + Uc         Case 2: summation
    OCEAN%ad_v(:,:,:,ADindex) = OCEAN%ad_v(:,:,:,ADindex) + Vc
  ```
---
First, let's consider several isotropic correlation scale values in native **ROMS `4D-Var`** for reference and comparison with **ROMS-JEDI**. It provides a measurement of the spreading influence patterns of the various scales when modeling the effect of **B**.

![Slide11](https://github.com/user-attachments/assets/ab74f5a0-649e-4a39-b021-d967d677df9f)
---
![Slide12](https://github.com/user-attachments/assets/d8547b4e-aa04-4c38-b9b4-659fb5308eb0)
---
![Slide13](https://github.com/user-attachments/assets/cffa8588-2bb9-4448-b76d-d64b7df5d56b)
---
![Slide14](https://github.com/user-attachments/assets/d852257a-ce71-4b82-9a19-6a5a79656f09)
---
![Slide15](https://github.com/user-attachments/assets/1677d9fe-5654-43ec-8ea1-0344404fafa2)
---
![Slide16](https://github.com/user-attachments/assets/4ef4dc4c-e400-4bda-a480-eff6008e3ecc)
---
Now, let's consider the solutions using **ROMS-JEDI** with **diffusion** or **BUMP/NICAS** operators in **SABER**. First, we use the **feature/convolve_uv** branch, which doesn't include the linear variable changes that de-stagger the ocean horizontal velocity components. However, we force the convolution of the staggered components (**Uc**, **Vc**). As explained below, this is possible because **ROMS** has a left- or bottom-index enumeration.

![Slide17](https://github.com/user-attachments/assets/db0224ab-61b7-482e-ada6-d5d3f96a646f)
---
![Slide18](https://github.com/user-attachments/assets/863a394c-fb97-41f4-9d30-321d6a658fd3)
---
Here, we consider the linear variable changes in the **TLM** and **ADM** kernels in the increment state vector, specifically the **C** to **A** and **A** to **C** transformations.

![Slide19](https://github.com/user-attachments/assets/1f330163-5c1e-4f48-8725-e342c214f5d1)
---
![Slide20](https://github.com/user-attachments/assets/ef39fd9f-d780-4390-8210-1b9fb9501c12)
---
![Slide21](https://github.com/user-attachments/assets/f54eb104-234e-485a-843b-f7457685814c)
---
![Slide22](https://github.com/user-attachments/assets/6817248d-75fc-4689-aa43-310f8a3d2de1)
---
Comparing the effects of rotation (**Ua**, **Va**) versus (**Uc**, **Vc**).  In native **ROMS**, the (**Uc**, **Vc**) are in the grid curvilinear coordinates. However, (**Ua**, **Va**) are located at the center of the grid cell and rotated in the geographical directions of **EAST** and **NORTH** for positive values. This is essential when assimilating ocean currents.

![Slide23](https://github.com/user-attachments/assets/c1bbec05-020c-4734-b87a-94f5e8618fb1)

---
 ## Deprecated Results

Here are the solutions for previous versions of the **ROMS-JEDI** interface, using the **develop** branch without the linear variable change for ocean currents. That is, the control and analysis vectors include **C**-grid velocity components. Notice that the increments for the **u**- and **v**-velocities are zero since they are not part of the control vector, so they are not convolved.

![Slide25](https://github.com/user-attachments/assets/2cd576b5-dd99-4ef2-bb6b-5e5aa4f68865)
---
![Slide26](https://github.com/user-attachments/assets/b5a9fb45-15ca-4e50-934a-ee9719997ff0)

- Alternatively, if the **feature/convolve_uv** branch is used, it forces the **C**-grid components (**Uc**, **Vc**) to be convolved. It is possible to trick the **ATLAS `FieldSet`** object since **ROMS** has a **left/bottom** (i,j) indices enumeration. Of course, this convolution is incorrect, but it is done for didactical purposes and to evaluate the correctness of variable changes for **C**-**A** and vice versa **A**-**C**.

  <img width="165" alt="image" src="https://github.com/user-attachments/assets/29cdfb2c-3290-4e31-a81b-fa6bfa9bea07">

![Slide27](https://github.com/user-attachments/assets/4b55f0c5-c828-49f9-9907-de90e194bdc3)
---
![Slide28](https://github.com/user-attachments/assets/564bc631-fdae-4568-83b7-410ced6fc649)



