<img width="824" alt="image" src="https://github.com/user-attachments/assets/df57238b-227e-4dd0-938d-31c1042095a0" />

## Description

A single-observation data assimilation test case helps assess tunable parameters and algorithm options. In particular, a single temperature and salinty observation is used to evaluate the horizontal momentum variable changes in the **4D-Var** algorithms.

**ROMS** uses an Arakawa staggered **C**-grid for horizontal current components (**u**, **v**), where **u**-velocities are evaluated on the **east-west** faces of the grid cells and **v**-velocities are discretized on the **north-south** faces, as shown below. The **w**-velocity component is also vertically staggered at the **top** and **bottom** of the grid cell faces. **ROMS** is discretized on a terrain-following orthogonal curvilinear grid, so the grid rotation must be considered when evaluating vector and tensor quantities. The staggering of state variables is solely done for numerical accuracy and to suppress spurious modes.

|   C-grid (i,j,k)          |    A-grid (i,j,k)        |
:--------------------------:|:-------------------------:
|<img width="400" alt="image" src="https://github.com/user-attachments/assets/c84e34a1-1595-400c-9a22-cdde4e06e889"> | <img width="400" alt="image" src="https://github.com/user-attachments/assets/4ec61b83-0b61-4cd9-8448-09173f719c63"> |

The **OOPS** generic building blocks are based on **ATLAS `FunctionSpace objects`**, which are defined in the **A**-grid. These objects evaluate all variables at the **center** of the grid cell. Therefore, there is a need to perform variable changes in the data assimilation control vector. In **ROMS-JEDI**, the ocean velocities are de-staggered from the **C**-grid to the **A**-grid and then converted back from the **A**-grid to the **C**-grid when computing the analysis state vector. This conversion required extensive testing because it involved the tangent linear and adjoint kernel transformations. Thus, a single observation **4D-Var** test with the default **WC13** application is convenient for evaluating such variable changes. Please refer to the following documentation for technical details: [https://github.com/JCSDA-internal/roms-jedi/wiki/Ocean-Currents-Variable-Changes](https://github.com/JCSDA-internal/roms-jedi/wiki/Ocean-Currents-Variable-Changes).

The figures below display the **WC13** bathymetry, indicating the locations of single temperature and salinity observations, as well as the results of **east-west** vertical cross sections. It also shows that values of the curvilinear rotation angle (radians) resulting in **`cos(Angler)`** nearly unity and **`sin(Angler)`** small of the order $10^{-3}$.

|   WC13 Bathymetry         |   WC13 Curvilinear angle |
:--------------------------:|:-------------------------:
|<img width="440" alt="image" src="https://github.com/user-attachments/assets/1fd1ca7b-df71-48c5-a1c0-1fec1b598c71"> | <img width="400" alt="image" src="https://github.com/user-attachments/assets/49804c68-79f7-4ec6-940a-bb28fb2f6f48"> |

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

![Slide11](https://github.com/user-attachments/assets/1df063c8-ebad-4f89-aab9-d4a45ee0f31b)
---
![Slide12](https://github.com/user-attachments/assets/558dfdc7-fdef-49b5-8d52-d9398de24e91)
---
![Slide13](https://github.com/user-attachments/assets/4a1ff6ba-a471-4ed5-b1d1-d24b3ca8f4a1)
---
![Slide14](https://github.com/user-attachments/assets/4b3a20b8-7192-4fb8-95a4-188301064783)
---
![Slide15](https://github.com/user-attachments/assets/498fd307-0a8b-4033-9d59-74e68fa221be)
---
![Slide16](https://github.com/user-attachments/assets/8c4c4061-8bc5-4d82-8b28-e9b57fb4e07d)
---
Now, let's consider the solutions using **ROMS-JEDI** with **diffusion** or **BUMP/NICAS** operators in **SABER**. First, we use the **feature/convolve_uv** branch, which doesn't include the linear variable changes that de-stagger the ocean horizontal velocity components. However, we force the convolution of the staggered components (**Uc**, **Vc**). As explained below, this is possible because **ROMS** has a left- or bottom-index enumeration.

![Slide17](https://github.com/user-attachments/assets/70960306-8c9d-441b-8770-3c6b2f5cee39)
---
![Slide18](https://github.com/user-attachments/assets/1aa5580d-07df-4e00-80bb-25c09d7f0cb7)
---
Here, we consider the linear variable changes in the **TLM** and **ADM** kernels in the increment state vector, specifically the **C** to **A** and **A** to **C** transformations.

![Slide19](https://github.com/user-attachments/assets/f2af408a-015d-4f53-a830-0f9167ca2500)
---
![Slide20](https://github.com/user-attachments/assets/fba42b95-35be-4095-b54a-cba03e871a43)
---
![Slide21](https://github.com/user-attachments/assets/203af906-7ffd-45fd-80c5-889f4d4f3f85)
---
![Slide22](https://github.com/user-attachments/assets/d6a76e66-6e5b-4b35-8b23-648498e56ebb)
---
Comparing the effects of rotation (**Ua**, **Va**) versus (**Uc**, **Vc**).  In native **ROMS**, the (**Uc**, **Vc**) are in the grid curvilinear coordinates. However, (**Ua**, **Va**) are located at the center of the grid cell and rotated in the geographical directions of **EAST** and **NORTH** for positive values. This is essential when assimilating ocean currents.

![Slide23](https://github.com/user-attachments/assets/98201e39-1b8b-44bb-bd95-e5b3c22cb1cc)

---
 ## Deprecated Results

Here are the solutions for previous versions of the **ROMS-JEDI** interface, using the **develop** branch without the linear variable change for ocean currents. That is, the control and analysis vectors include **C**-grid velocity components. Notice that the increments for the **u**- and **v**-velocities are zero since they are not part of the control vector, so they are not convolved.

![Slide25](https://github.com/user-attachments/assets/37166ad9-7dc3-44ad-b26e-eecbfa92f7b8)
---
![Slide26](https://github.com/user-attachments/assets/63671c0d-add1-4595-b120-450c27016901)

- Alternatively, if the **feature/convolve_uv** branch is used, it forces the **C**-grid components (**Uc**, **Vc**) to be convolved. It is possible to trick the **ATLAS `FieldSet`** object since **ROMS** has a **left/bottom** (i,j) indices enumeration. Of course, this convolution is incorrect, but it is done for didactical purposes and to evaluate the correctness of variable changes for **C**-**A** and vice versa **A**-**C**.

  <img width="165" alt="image" src="https://github.com/user-attachments/assets/290e138f-d499-4212-861d-534ea14844d1" />

![Slide27](https://github.com/user-attachments/assets/3296fc64-3e90-4102-8141-78cffcaf086d)
---
![Slide28](https://github.com/user-attachments/assets/a1b51779-1ff8-49f5-96f7-c3d16a49f4e5)

