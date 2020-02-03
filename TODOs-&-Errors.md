- revamp regression
  - cleaner
  - tested
  - accept the weird macro situations
    - "skipping due to weird macros", checked by hand so far
    - MPI_Alloc_mem
    - MPI_Win_allocate
    - MPI_Win_allocate_shared
    - MPI_Win_shared_query
  - allow plugin based architecture, find specials
    - find parameters with different names
    - find differing LIS types without whole diffing
  - F08 POLY expressed causes name collision, not important for regression, but for comparison
    - how can we identify the polymorphic F08 bindings? there is no name difference...

- rename KINDs to reasonable/understandable names

- pythonization
  - allow entire parameters to only exist on embiggened version
    - MPI_Type_get_contents, needs additional parameters, ie new function with similar name
      - these are not just POLY KINDs

- Rolf feedback
  - state corrections, from prior to 4.x, they were wrong before we just replicated
  - chapter 7 corrections, with changes to prior bindings, deferred until after pythonization

- **nicer indentation through Latex**
  - MPI_Comm_spawn_multiple
    - array_of_commands, array_of_argv, linebreak without indentation
  - MPI_Type_indexed
    - newtype parameter in LIS prototype is split to "new-\ntype"
      - just new line on comma, don't allow line breaking a parameter name
  - MPI_Error_class is split by a two pages table