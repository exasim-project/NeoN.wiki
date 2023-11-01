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

