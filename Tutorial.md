<img width="824" height="163" alt="image" src="https://github.com/user-attachments/assets/35e1897b-2663-4003-a53e-755e79b6c88d" />

The following instructions provide a step-by-step guide for installing, configuring, compiling, and running the **ROMS-JEDI** generic data assimilation interface. By default, **ROMS-JEDI** is configured for the coarse U.S. West Coast **WC13** application, which is also used in **native ROMS 4D-Var** drivers and adjoint-based algorithms. This guide is intended for advanced users familiar with **ROMS** and data assimilation.

While following these instructions may seem straightforward, like preparing a favorite dish, it's important to note that the algorithms involved are highly complex. A strong understanding and expertise are required to apply them effectively to your **ROMS** application.

The **ROMS-JEDI** interface utilizes the public Joint Effort for Data Assimilation Integration (**JEDI**) framework, a set of model-agnostic building blocks hosted in the Joint Center for Satellite Data Assimilation (**JCSDA**) GitHub repositories. The **JEDI** repositories need not be downloaded since they are cloned during configuration. For more information about **JEDI**, please visit https://www.jcsda.org/jedi-academies.

>[!CAUTION]
> - Before you begin, please ensure that the **Spack-Stack** libraries for either **Intel** or **GNU** compilers are installed on your
> computer. Installing **Spack-Stack** can be complex and requires technical expertise and administrative privileges on your system. It is
> recommended to use a **Linux** workstation, **Linux** cluster, or High-Performance Computing (**HPC**) systems. Installing **Spack-Stack**
> on **macOS** or Windows computers is challenging. For more information on how to build **Spack-Stack**, please visit
> [ROMS-JEDI wiki page](https://github.com/myroms/roms-jedi/wiki/Building-Spack%E2%80%90Stack).

---