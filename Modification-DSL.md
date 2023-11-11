## To reach the intermediate goal (functioning DSL with a new backend with GPU extensibility):

### following data is required to generate the DSL(please add missing): 
* sparse matrix (fvMesh derives from lduMesh)
* time step size (polyMesh derives from objectRegistry that stores the time)
* field data  (geometricField)
* boundary data (geometricField)
* field data from previous time steps (e.g. backwardDDTScheme)
* mesh 
   * points/faces (fvMesh derived from primitive Mesh)
   * connectivity (fvMesh derived from primitive polyMesh)
* cell stencil:
   * face to cells (fvMesh derived from primitive polyMesh)
   * cell to cells (fvMesh derived from primitive polyMesh)
* object database (objectRegistry in OF) (Note: cache gradient fields non orthogonality correction/ limiters) 
* dictionary specifying the discretization schema (fvMesh derived from fvSchemes)
* dictionary specifying the solution strategy (fvMesh derived from fvSolution)

 ### This should make the software design issue obvious:

![grafik](https://github.com/exasim-project/NeoFOAM/assets/16381681/61563318-77a4-41a7-bad6-81c67d39b8b6)

![grafik](https://github.com/exasim-project/NeoFOAM/assets/16381681/2d72b93b-277b-4257-add0-4aff508ad536)


## The issue with the current DSL
The main issue with the current design is that the responsibility is spread over multiple classes. This makes the addition of new schemes extremely challenging:
```mermaid
---
title: Rough sketch of the current DSL of OpenFOAM
---
erDiagram
    fvMatrix ||--|{ Operators: "return tmp<fvMatrix> "
    fvMatrix ||--|| LduMatrix: inhertit 
    GeometricField }|--|| BoundaryConditions : has
    BoundaryConditions {
      field boundaryField()
      field fixedValue()
      field mixedValue()
      field gradient()
      LDUMatrixInformation Coeffs()
    }
    BoundaryConditions ||--|| Operators: "stores the information how to construct the matrix"
    GeometricField ||--|| fvMesh : reference
    GeometricField }|--|| Operators : required
    fvMesh ||--|| LduMatrix: inherit
    MatrixSolvers ||--|| LduMatrix : solves
    Operators ||--|| fvMesh : "accesses fvSchemes and objectRegistry"
    Operators ||--|{ DivOperator : derived
    Operators ||--|{ LaplacianOperator : derived
    Operators ||--|{ TimeOperator : derived
```
The main takeaway from the sketch of the class diagram is that all classes forming the DSL of OpenFOAM are strongly coupled.
## Required data for the DSL
As the goal of this project is to modernize the core of OpenFOAM, we begin by sketching the required data to build a DSL similar to that of OpenFOAM:
```mermaid
---
title: required data needed for the DSL
---
erDiagram
    SparseMatrix ||--|| Operators: construct
    Operators ||--|| objectRegistry: "e.g cache gradientFields"
    Operators ||--|| internalFieldData: requires
    Operators ||--|| geometricalData: "need: e.g. non-orthogonaltiy "
    Operators ||--|| stencil: "connection between faces and cells"
    Operators ||--|| boundaryFieldData: requires
    boundaryFieldData{
      field boundaryField()
      field fixedValue()
      field mixedValue()
    }
    Operators ||--|| dictionary: "which scheme?"
```
As can be seen from the figure, quite a lot of data is needed to construct the DSL, with the less obvious being the dictionary and the objectRegistry. The information passed to the fvVectorMatrix states which operators should be used and on which fields they operate. This is why the GeometricField stores the boundary information and a reference to the mesh. The mesh stores the geometrical information (e.g., cell centers), the addressing (faceOwner, faceNeighbour, etc.), the objectRegistry (a database), and the dictionary which specify with exact scheme to run (Gauss linear, Gauss upwind).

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

## Proposal of a new architecture

### requirements for the new architecture


1. simalarity to the current DSL (shouldn't alienate the current users)
2. Extensibility and maintainability 
3. capabilty to run on accelrators e.g. GPU 
4. ability to integrate explicit and implicit time integration methods (projection methods and PIMPLE(C) in the same framework)


The current design DSL does not support RK4 methods. A good description of the requirement can be found in the sundials manual:

> ARKStep supports ODE systems posed in split, linearly-implicit form:
> $$
>  M(t) \dot{y} = f^E(t,y) + f^I(t,y), \quad y(t_0) = y_0, 
> $$
> where $ t $ is the independent variable, $y $ is the set of dependent variables, $M $ is a user-specified, nonsingular operator, with the right-hand side function partitioned into:
> 
>   - $ f^E(t,y) $ contains the "nonstiff" time scale components to be integrated explicitly,
>   - $ f^I(t,y) $ contains the "stiff" time scale components to be integrated implicitly.
> 
> Either of these operators may be disabled, allowing for fully explicit, fully implicit, or combination implicit-explicit (ImEx) time integration.
> 
> The algorithms used in ARKStep are adaptive- and fixed-step additive Runge–Kutta methods, which are defined by combining two complementary Runge–Kutta methods: one explicit (ERK) and the other diagonally implicit (DIRK). This combination allows for accurate and efficient time integration of stiff, nonstiff, and mixed stiff/nonstiff systems. Only the components in $ f^I(t,y) $ must be solved implicitly, which allows for splittings tuned for use with optimal implicit solver algorithms.
> 
> ARKODE includes a wide array of built-in methods, such as adaptive explicit methods of orders 2-8, adaptive implicit methods of orders 2-5, and adaptive ImEx methods of orders 3-5.

The main issue are the point 3 and 4 that require a completely new design. An option is to evaluate the operators lazyily meaning that the only store the information about the terms of the PDE but donot to evaluate them directly.

```mermaid
---
title: required data needed for the DSL
---
erDiagram
    EqnSystemSolver ||--|{ EqnSystem: solves
    EqnSystem ||--|| Mesh: injects
    Mesh ||--|| geometricalData: stores
    Mesh ||--|| stencils: stores
    Mesh ||--||  connectivity: stores
    EqnSystem ||--|| objectRegisty: injects
    EqnSystem ||--|| executor: specifies
    EqnSystem }o--|| explicitTerm: composed
    EqnSystem }o--|| implicitTerm: composed
    EqnSystem }o--|| temporalTerm: composed
    explicitTerm ||--|| EqnTerm: construct
    implicitTerm ||--|| EqnTerm: construct
    temporalTerm ||--|| EqnTerm: construct
    EqnTerm ||--|| geometricalField: "requires"
    EqnTerm ||--|| dictionary: injects
    geometricalField ||--|| internalField: requires
    geometricalField ||--|{ boundaryField: requires
    boundaryField{
      field boundaryField()
      field fixedValue()
      field mixedValue()
    }
```

For the user, the new domain-specific language (DSL) might be presented as follows:
```cpp
EqnSystem UEqn
(
  fvMesh,
  fvSchemes, // used look up the appropiated name in fvSchemes
  (
      fvm::ddt(U,"ddt(U)") // ability to name the function
    + fvm::div(phi, U)
    - fvm::laplacian(nu, U)
    ==
    force
  )
);

solve(UEqn, fvSolution) // will look up U
```

This design enables the addition of new numerical methods to OpenFOAM, such as FEM (potentially with deal.II) or AMR-FVM (using libraries like AMReX or t8code). These numerical methods cannot be mixed within a single domain or region, but they could be coupled at the matrix level across boundary conditions since they utilize the same matrix interface. (It should be noted that while this is feasible with AMReX and t8code, deal.II would require verification). Consequently, each numerical scheme must implement its own mesh and GeometricField. It should be noted that the mesh needs to have a similar interface through an adapter pattern to the postProcessing functionality can be shared between the methods.

But how to make it work for the classical centered FVM:

```mermaid
---
title: detailed design of the operator
---
erDiagram
    temporalTerm ||--|| EqnTerm: derived
    implicitTerm ||--|| EqnTerm: derived
    explicitTerm ||--|| EqnTerm: derived
    explicitTerm {
      EqTermType explicit
      field scale
      function scale
    }
    implicitTerm {
      EqTermType implicit
      field scale
      function scale
    }
    temporalTerm {
      EqTermType temporal
      field scale
      function scale
    }
    EqnTerm {
      Enum EqTermType
    }
    EqnTerm ||--|| geometricalField: "requires"
    EqnTerm ||--|| EnumName:  " "
    EnumName {
        string temporalTerm
        string implicitTerm
        string explicitTerm
    }
    EqnTerms {
      vector[EqnTerm] eqnterms_
      ADDoperator appendToList
      SUBoperator appendToList
    }
    EqnTerms ||--|| fvmddT : "returns EqnTerms: temporalTerm"
    EqnTerms ||--|| fvmdiv : "returns EqnTerms: implicitTerm"
    EqnTerms ||--|| fvmLaplacian : "returns EqnTerms: implicitTerm"
    EqnTerms ||--|| fvcdiv : "returns EqnTerms:  explicitTerm"
```

The core class is EqnTerms, which holds a vector of EqnTerm. These can be cast into one of three types which would be scaled to account for subtraction, addition, or an interaction with a GeometricField. 
One drawback of this approach is complex expressions needed to scale the operators, which could be mitigated by using expression templates, or a different syntax, perhaps utilizing std::function:

```
fvm::ddt(U)*alpha1 // works
fvm::ddt(U)*(1-alpha1) // needs direct evaluation
fvm::ddt(U)*([](label celli) { return 1 + alpha[celli]; }) // can be stored in std::function?
```

