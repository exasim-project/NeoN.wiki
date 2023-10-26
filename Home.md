Welcome to the NeoFOAM wiki!

NeoFOAM is a drop in  replacement prototype for OpenFOAMs core libraries `libfiniteVolume.so` and `libOpenFOAM.so`. 

Features:
- Modern C++20 compliant
- Modular:
  - Add legacy code as plugins
  - Allow external plugins
- GPU matrix assembly
- Unit tests


***

icoFoam shared libraries dependency

```
Making dependencies: icoFoam.C
g++ -std=c++11 -m64 -pthread -DOPENFOAM=2306 -DWM_DP -DWM_LABEL_SIZE=32 -Wall -Wextra -Wold-style-cast -Wnon-virtual-dtor -Wno-unused-parameter -Wno-invalid-offsetof -Wno-attributes -Wno-unknown-pragmas -O3  -DNoRepository -ftemplate-depth-100  
   -I/home/greole/OpenFOAM/openfoam/src/finiteVolume/lnInclude -I/home/greole/OpenFOAM/openfoam/src/meshTools/lnInclude -iquote. -IlnInclude -I/home/greole/OpenFOAM/openfoam/src/OpenFOAM/lnInclude -I/home/greole/OpenFOAM/openfoam/src/OSspecific/POSIX/lnInclude   -fPIC -c icoFoam.C -o /home/greole/OpenFOAM/openfoam/build/linux64GccDPInt32Opt/applications/solvers/incompressible/icoFoam/icoFoam.o
g++ -std=c++11 -m64 -pthread -DOPENFOAM=2306 -DWM_DP -DWM_LABEL_SIZE=32 -Wall -Wextra -Wold-style-cast -Wnon-virtual-dtor -Wno-unused-parameter -Wno-invalid-offsetof -Wno-attributes -Wno-unknown-pragmas -O3  -DNoRepository -ftemplate-depth-100  -I/home/greole/OpenFOAM/openfoam/src/finiteVolume/lnInclude -I/home/greole/OpenFOAM/openfoam/src/meshTools/lnInclude -iquote. -IlnInclude -I/home/greole/OpenFOAM/openfoam/src/OpenFOAM/lnInclude -I/home/greole/OpenFOAM/openfoam/src/OSspecific/POSIX/lnInclude   -fPIC -Xlinker --add-needed -Xlinker --no-as-needed  /home/greole/OpenFOAM/openfoam/build/linux64GccDPInt32Opt/applications/solvers/incompressible/icoFoam/icoFoam.o -L/home/greole/OpenFOAM/openfoam/platforms/linux64GccDPInt32Opt/lib \
    -lfiniteVolume -lmeshTools -lOpenFOAM -ldl  \
     -lm -o /home/greole/OpenFOAM/openfoam/platforms/linux64GccDPInt32Opt/bin/icoFoam
```

```
lddtree
    libfiniteVolume.so => /home/greole/OpenFOAM/openfoam/platforms/linux64GccDPInt32Opt/lib/libfiniteVolume.so
        libfileFormats.so => /home/greole/OpenFOAM/openfoam/platforms/linux64GccDPInt32Opt/lib/libfileFormats.so
        libsurfMesh.so => /home/greole/OpenFOAM/openfoam/platforms/linux64GccDPInt32Opt/lib/libsurfMesh.so
    libmeshTools.so => /home/greole/OpenFOAM/openfoam/platforms/linux64GccDPInt32Opt/lib/libmeshTools.so
    libOpenFOAM.so => /home/greole/OpenFOAM/openfoam/platforms/linux64GccDPInt32Opt/lib/libOpenFOAM.so
        libz.so.1 => /lib64/libz.so.1
    libdl.so.2 => /lib64/libdl.so.2
        ld-linux-x86-64.so.2 => /lib64/ld-linux-x86-64.so.2
    libstdc++.so.6 => /lib64/libstdc++.so.6
    libm.so.6 => /lib64/libm.so.6
    libgcc_s.so.1 => /lib64/libgcc_s.so.1
    libpthread.so.0 => /lib64/libpthread.so.0
    libc.so.6 => /lib64/libc.so.6
    libPstream.so => /home/greole/OpenFOAM/openfoam/platforms/linux64GccDPInt32Opt/lib/mvapich2-2.3/libPstream.so
        libmpi.so.12 => /opt/mvapich2/gdr/2.3.7/no-mcast/no-openacc/rocm5.1/mofed5.0/mpirun/gnu10.3.1//lib64/libmpi.so.12
            libamdhip64.so.5 => /opt/rocm-5.2.0/hip/lib/libamdhip64.so.5
                libamd_comgr.so.2 => /opt/rocm-5.2.0/lib/libamd_comgr.so.2
                    libtinfo.so.6 => /lib64/libtinfo.so.6
                libhsa-runtime64.so.1 => /opt/rocm-5.2.0/lib/libhsa-runtime64.so.1
                    libelf.so.1 => /lib64/libelf.so.1
                    libdrm.so.2 => /lib64/libdrm.so.2
                    libdrm_amdgpu.so.1 => /lib64/libdrm_amdgpu.so.1
            libnuma.so.1 => /lib64/libnuma.so.1
            libudev.so.1 => /lib64/libudev.so.1
                libmount.so.1 => /lib64/libmount.so.1
                    libblkid.so.1 => /lib64/libblkid.so.1
                    libuuid.so.1 => /lib64/libuuid.so.1
                    libselinux.so.1 => /lib64/libselinux.so.1
                        libpcre2-8.so.0 => /lib64/libpcre2-8.so.0
            libpciaccess.so.0 => /lib64/libpciaccess.so.0
            libxml2.so.2 => /lib64/libxml2.so.2
                liblzma.so.5 => /lib64/liblzma.so.5
            librt.so.1 => /lib64/librt.so.1
            libgfortran.so.5 => /lib64/libgfortran.so.5
            libquadmath.so.0 => /lib64/libquadmath.so.0
```

***

Even in core libraries there is a lot more stuff we don't want to touch.    
```
nm -C -D  --defined-only libOpenFOAM.so | wc -l
26373
nm -C -D  --defined-only libfiniteVolume.so| wc -l
51481
```

***
# Compiler Flags for compiling icoFoam.C

content of `Make/options`
```
  EXE_INC = \
      -I$(LIB_SRC)/finiteVolume/lnInclude \
      -I$(LIB_SRC)/meshTools/lnInclude
  
  EXE_LIBS = \
      -lfiniteVolume \
      -lmeshTools
```

***

# Includes of icoFoam.C

## Includes for class definitions 
 - [fvCFD.H](https://www.openfoam.com/documentation/guides/latest/api/fvCFD_8H_source.html) under src/finiteVolume/cfdTools/general/include/
 - [pisoControl.H](https://www.openfoam.com/documentation/guides/latest/api/pisoControl_8H_source.html)
 - [postProcess.H](https://www.openfoam.com/documentation/guides/latest/api/postProcess_8H_source.html)
 - addCheckCaseOptions.H
 - setRootCaseOptions.H

## State creating includes
These includes present a standardized way to create commonly required state of a simulation, ie for the creation of time an mesh instances

 - [createTime.H](https://www.openfoam.com/documentation/guides/latest/api/createTime_8H_source.html) -> [Foam::Time](https://www.openfoam.com/documentation/guides/latest/api/classFoam_1_1Time.html)
 - [createMesh.H](https://www.openfoam.com/documentation/guides/latest/api/createMesh_8H_source.html) -> [Foam::fvMesh](https://www.openfoam.com/documentation/guides/latest/api/classFoam_1_1fvMesh.html)
 - createFields.H -> case dependent, volVectorField, volScalarField, dimensionedScalar, IODictionary
 - initContinuityErrs.H
 - courantNo.H
 - [createPhi.H](https://www.openfoam.com/documentation/guides/latest/api/applications_2solvers_2incompressible_2shallowWaterFoam_2createPhi_8H.html#details) (is that correct??) -> [surfaceScalarField](https://www.openfoam.com/documentation/guides/latest/api/namespaceFoam.html#a625a5be4b29d27fa4e5d9e36ba649307)

***
# Use of classes in icoFoam.C

 - [Foam::Time](https://www.openfoam.com/documentation/guides/latest/api/classFoam_1_1Time.html) (created in createTime.H)
 - [Foam::fvMesh](https://www.openfoam.com/documentation/guides/latest/api/classFoam_1_1fvMesh.html) (created in createMesh.H)
 - [fvVectorMatrix](https://www.openfoam.com/documentation/guides/latest/api/classFoam_1_1fvMatrix.html)
 - [volScalarField](https://www.openfoam.com/documentation/guides/latest/api/classFoam_1_1GeometricField.html) -> `typedef GeometricField<scalar, fvPatchField, volMesh> volScalarField;`
 - [volVectorField](https://www.openfoam.com/documentation/guides/latest/api/classFoam_1_1GeometricField.html) -> `typedef GeometricField<scalar, fvPatchField, volMesh> volScalarField;`
 - [surfaceScalarField](https://www.openfoam.com/documentation/guides/latest/api/classFoam_1_1GeometricField.html) -> `typedef GeometricField<scalar, fvsPatchField, surfaceMesh> surfaceScalarField `
 - IODictionary
 - dimensionedScalar

# Details of fvMesh
defined in finiteVolume/fvMesh/fvMesh.C

# Details of GeometricField
[GeometricField](https://www.openfoam.com/documentation/guides/latest/api/classFoam_1_1GeometricField.html) is a [DimensionedField](https://www.openfoam.com/documentation/guides/latest/api/classFoam_1_1DimensionedField.html)

Usually constructed from IOobject and a [Foam::fvMesh](https://www.openfoam.com/documentation/guides/latest/api/classFoam_1_1fvMesh.html)

# PDE example

```
fvVectorMatrix UEqn
(
   fvm::ddt(U)
   + fvm::div(phi, U)
   - fvm::laplacian(nu, U)
   ==
   force
);

solve(UEqn == -fvc::grad(p));
```


***

```mermaid
  graph TD;
      A-->B;
      A-->C;
      B-->D;
      C-->D;
```

```mermaid
classDiagram
    Animal <|-- Duck
    Animal <|-- Fish
    Animal <|-- Zebra
    Animal : +int age
    Animal : +String gender
    Animal: +isMammal()
    Animal: +mate()
    class Duck{
      +String beakColor
      +swim()
      +quack()
    }
    class Fish{
      -int sizeInFeet
      -canEat()
    }
    class Zebra{
      +bool is_wild
      +run()
    }
```
