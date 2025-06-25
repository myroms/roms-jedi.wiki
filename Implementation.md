<img width="824" alt="image" src="https://github.com/user-attachments/assets/004cfe4b-103b-4269-826c-9779b3408cb0" />

Mostly any modern geophysical model can be connected to the **JEDI** framework, provided that the following predefined abstract C++/Fortran **classes** or **building blocks** are coded:

| CLASS     |  Description |
| --------- | ------------ |
| **ErrorCovarinace** | Background error covariance, training, and modeling (**SABER**: BUMP/NICAS) |
| **Field/Fields** | Elemental operators to manipulate a field or a set of fields to the model state/increment vector and metadata |
| **Geometry** | Application grid definition, including coordinates, metrics, parallel decomposition, and operators |
| **GeometryIterator** | Methods to set/get state fields over specified grid points in **LETKF** applications |
| **Increment** | Procedures to operate on the increment vector that extends/inherits from the **Fields** class |
| **LinearModel** | Initializes, runs, and finalizes Tangent Linear and Adjoint model dynamical/numerical kernels |
| **LinearVariableChange** | Tangent/adjoint increment vector variables transformation from one field to another |
| **Localization** | Model Ensemble Localization (**SABER**: BUMP/NICAS) |
| **Model** | Initializes, runs, and finalizes the Nonlinear model dynamical/numerical kernel |
| **ModelBias** | Augmented State or Augmented Control variables |
| **ModelData** | It sets **ROMS-JEDI** control variables for **OOPS** |
| **NormGradient** | It applies the gradient norm to the increment vector |
| **State** | Procedures to operate on the state vector that extends/inherits from the **Fields** class |
| **Trajectory** | Methods to process the Nonlinear trajectory that linearizes the tangent linear and adjoint models |
| **Util** | ROMS-JEDI support functions and routines |
| **VariableChange** | Nonlinear state vector variables transformation from one field to another |

## Code Design

Below is a diagram showing the interoperability mechanism for the **`Geometry Class`** that allows **Fortran** to invoke **C++** functions and vice versa for **C++** to invoke **Fortran** procedures.

<img width="863" alt="image" src="https://github.com/JCSDA-internal/roms-jedi/assets/23062912/90d9752e-2036-40b0-a78f-8602de5c01c6">
