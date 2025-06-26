<img width="824" alt="image" src="https://github.com/user-attachments/assets/7b6ff6e5-bc8d-4b97-a49e-46d5472456bd">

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

<img width="863" alt="image" src="https://github.com/user-attachments/assets/5076ec1d-af21-4d7d-8118-0958ba6014c6">
