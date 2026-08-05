# Abstract models and fields

UPSY uses abstract Fortran classes to define a common interface for models.
The abstract type `atype_model` is the starting point, which stores (a pointer
to) the model mesh, keeps track of any fields that are used by the model, and
provides procedures for memory management and model operation. UFEMISM defines
extensions of this abstract type to create its various component models: ice
dynamics, ocean, climate, SMB, etc. Each model is defined as an abstract type
that contains the variables and functionality that are common to all
implementations of that model. The specific implementations are defined as
concrete extensions of the abstract model type, and contain the variables and
functionality that are specific to that implementation. The memory management
and model operation routines are defined as deferred procedures in the abstract
model type, ensuring that the API is consistent across the different
implementations.

## Demo model example

An example implementation can be be found in
[`src/UPSY/models/demo_model/`](https://github.com/UPSY-group/UPSY-models/tree/main/src/UPSY/models/demo_model).
Here, the `demo_model` represents one of UFEMISM's component models (ice
dynamics, SMB, climate, etc.), with two implementations, `demo_model_a` and
`demo_model_b`, comparable to e.g. the `prescribed` and `IMAU-ITM` SMB models.
The class diagram describing these different classes looks like this:

```mermaid
classDiagram

    class atype_model {
      procedure :: allocate_model()
      procedure :: deallocate_model()
      procedure :: initialise_model()
      procedure :: run_model()
      procedure :: remap_model()
      variable :: metadata
      variable :: mesh pointer
      variable :: fields functionality
    }

    class atype_demo_model_data {
      variable :: H
      variable :: u_3D
      variable :: v_3D
      variable :: mask_ice
      variable :: T2m
    }

    class atype_demo_model {
      procedure :: allocate()
      procedure :: deallocate()
      procedure :: initialise()
      procedure :: run()
      procedure :: remap()
      procedure, deferred :: allocate_demo_model()
      procedure, deferred :: deallocate_demo_model()
      procedure, deferred :: initialise_demo_model()
      procedure, deferred :: run_demo_model()
      procedure, deferred :: remap_demo_model()
    }

    class type_demo_model_a {
      procedure :: allocate_demo_model()
      procedure :: deallocate_demo_model()
      procedure :: initialise_demo_model()
      procedure :: run_demo_model()
      procedure :: remap_demo_model()
      variable :: till_friction_angle
    }

    class type_demo_model_b {
      procedure :: allocate_demo_model()
      procedure :: deallocate_demo_model()
      procedure :: initialise_demo_model()
      procedure :: run_demo_model()
      procedure :: remap_demo_model()
      variable :: beta_sq
    }

  atype_model --|> atype_demo_model_data
  atype_demo_model_data --|> atype_demo_model
  atype_demo_model --|> type_demo_model_a
  atype_demo_model --|> type_demo_model_b

```

## Separate abstract classes for variables and procedures

The first thing we notice is that the demo model is separated into the
data-only class `atype_demo_model_data`, and the extension `atype_demo_model`
which adds the procedures. The reason for this is that most model require
access to variables from other model in order to run: the SMB model needs
data from the climate model, the ice dynamics model needs data from the SMB,
BMB, and bed geometry models, etc. Separating the data of a model into a
base class prevents circular dependencies (e.g. when the climate matrix
model and the IMAU-ITM SMB model need access to each others data).

## Standard procedures for model memory management and operation

The abstract demo model type atype_demo_model defines a few procedures that
make up the interface through which the model should be operated by UFEMISM:

* `allocate`: allocate hybrid distributed/shared memory for all the model's
variables on the current model mesh
* `deallocate`: free up all the memory
* `initialise`: set variables to appropriate initial values
* `run`: perform a single time step or leg of the model
* `remap`: remap all the variables of the model to a new mesh

For most models, these five procedures are sufficient. For models that are
only meant to group related variables (e.g. the ice_geometrymodel), the run
procedure might not be necessary.

## Regular and deferred procedures

We notice that atype_demo_model defines the standard procedures as regular
procedures, but also defines `deferred`<sup><a href="#fn-deferred">1</a></sup>
versions of those procedures, which have their names extended with _demo_model,
e.g. `allocate_demo_model`. The user calls the standard procedures in the same
manner regardless of which demo model implementation is actually used:

```fortran
call demo_model%allocate  ( region_name, mesh, nz)
call demo_model%initialise( H0, till_friction_angle_uniform, beta_sq_uniform)
call demo_model%run       ( H_new, dH)
```

These first call the corresponding routines defined in `atype_model`, which
perform the operations that are common to all models. Then they perform the
operations that are common to all demo models, and lastly they call the
deferred procedures, which contain the things that are specific to each
individual demo model implementation, e.g.:

```fortran
subroutine demo_model%allocate( self, region_name, mesh, nz)
  ! Allocate stuff that is common to all models
  call self%allocate_model( region_name, mesh)
  ! Allocate stuff that is common to all demo models
  call self%create_field( self%H, mesh, ...)
  call self%create_field( self%u_3D, mesh, ...)
  call self%create_field( self%v_3D, mesh, ...)
  call self%create_field( self%mask_ice, mesh, ...)
  call self%create_field( self%T2m, mesh, ...)
  ! Allocate stuff that is specific to each individual demo model implementation
  call self%allocate_demo_model(nz)
end subroutine demo_model%allocate
```

The exact argument lists are omitted here for readability; see
`src/UPSY/models/demo_model/demo_model_basic.f90` for the full calls.


<sub id="fn-deferred"><b>1</b> Deferred procedures are a Fortran construct where
only the procedure interface (its name, and the names and types of its in/output
variables) is defined in the abstract type, while the actual function body is
implemented in concrete extensions of that abstract type. This means that
atype_demo_model_a and atype_demo_model_b are required by the compiler to contain
procedures called allocate_demo_model, deallocate_demo_model, etc., with the exact
list of in/output variables defined in the interface.</sub>

## Field system in UPSY

The fields system is implemented mainly in:

* `src/UPSY/fields`

The fields API is structured in two layers:

1. **Field objects** (`atype_field` and concrete field types): metadata +
grid/mesh context + data pointer + operations.
2. **Field registry** (`type_fields_registry`): owns and manages a heterogeneous
collection of fields, and is in turn owned by `atype_model`.

This extends the abstract-model pattern above: models keep their standard
`allocate/deallocate/initialise/run/remap` lifecycle, while the field registry
centralises the repeated per-field operations inside that lifecycle.

### Field class hierarchy

```mermaid
classDiagram

  class atype_model {
    +create_field(...)
    +reallocate_field(...)
    +remap_field(...)
    +write_to_restart_file(...)
    +read_from_restart_file(...)
    -flds_reg: type_fields_registry
  }

  class type_fields_registry {
    -items: array of type_field_box
  }

  class type_field_box {
    -p: atype_field
  }

  class atype_field {
    +operator==(other)
    +reallocate(...)
    +remap(...)
    +write_to_netcdf(...)
    +read_from_netcdf(...)
    -name/long_name/units/remap_method
    -grid: type_grid or type_mesh
    -Arakawa_grid: type_Arakawa_grid
  }

  class atype_field_2D
  class atype_field_3D {
    -third_dimension: type_third_dimension
  }

  class type_field_logical_2D {-d_nih(:): logical}
  class type_field_int_2D     {-d_nih(:): integer}
  class type_field_dp_2D      {-d_nih(:): real(dp)}
  class type_field_logical_3D {-d_nih(:,:): logical}
  class type_field_int_3D     {-d_nih(:,:): integer}
  class type_field_dp_3D      {-d_nih(:,:): real(dp)}

  atype_model *-- type_fields_registry : owns
  type_fields_registry *-- type_field_box : boxed polymorphic items
  type_field_box <|-- atype_field

  atype_field <|-- atype_field_2D
  atype_field <|-- atype_field_3D

  atype_field_2D <|-- type_field_logical_2D
  atype_field_2D <|-- type_field_int_2D
  atype_field_2D <|-- type_field_dp_2D

  atype_field_3D <|-- type_field_logical_3D
  atype_field_3D <|-- type_field_int_3D
  atype_field_3D <|-- type_field_dp_3D
```

### Hierarchy of abstract field classes

`atype_field` is the abstract base type for all fields.

It provides:

* **Metadata**: `name`, `long_name`, `units`, `remap_method`
* **Discretisation**:
  * parent grid/mesh pointer (`type_grid` or `type_mesh`)
  * Arakawa staggering (`a`, `b`, `c`)
  * parallel ownership info (`pai`)
* **Core operations**:
  * `reallocate` (mesh update without memory)
  * `remap` (mesh update with reprojecting the data, includes reallocating memory)
  * NetCDF write/read

#### 2-D and 3-D abstract specialisations

This split by rank (2-D versus 3-D), combined with the split by data type
(logical/integer/dp), exists for a practical Fortran reason: while polymorphic
declaration can in principle hide the data type of `d_nih` (via
`class(*)`), its rank cannot be delegated in the same way for the required
typed operations. In other words, the implementation still needs explicit
rank-specific and type-specific field classes.

For 3-D fields, `third_dimension` describes whether the third dimension is
e.g. the scaled vertical coordinate zeta of an englacial variable, the month
of a monthly climate variable, or the depth of an oceanic varaible.

#### Concrete field classes

There are six concrete classes, split by rank and data type:

* 2-D: `type_field_logical_2D`, `type_field_int_2D`, `type_field_dp_2D`
* 3-D: `type_field_logical_3D`, `type_field_int_3D`, `type_field_dp_3D`

Each holds a typed pointer `d_nih` to the actual hybrid shared/distributed memory array.
Note that this is only a pointer; the actual memory is located in the Fortran basic
intrinsic type array owned by the model. E.g., for the ice thickness variable of the
ice geometry model, the memory is located at `ice%Hi`, and the pointer `d_nih` in the
field object with name 'Hi' is associated with this memory.

### Functionality

#### Creation

A call to `model%create_field` will:

1. Append a new entry to the array of `type_field_box` items in the fields registry at `model%flds_reg`.
2. Set the field's metadata and discretisation info.
3. Allocate hybrid distributed/shared memory.

#### Remapping/reallocation

A call to `model%remap_field` will:

1. Reallocate the hybrid memory to match the new mesh.
2. Perform the actual remapping, using the `remapping_method` specified to `create_field`.
3. Update stored grid pointer + parallel array info.

Note that a call to `model%remap_field` requires both the name of the field
(which is used to look up the relevant entry in the fields registry) and the Fortran
basic intrinsic array. E.g., if you want to remap the ice thickness of your ice-sheet
model, you must `call ice%remap_field( 'Hi', ice%Hi)`.

Note that only double-precision fields are actually remapped; for logical and integer
fields, the interpolation would yield meaningless results anyway, so they are
simply reallocated.

#### NetCDF I/O

Any field can be written to/read from NetCDF by calling `write_to_netcdf` and `read_from_netcdf`.

At model level, restart I/O (`write_to_restart_file`, `read_from_restart_file`) simply delegates
to the field registry after setting up/opening the NetCDF file.

### The fields registry

The registry is a heterogeneous container (`type_field_box` wrapping `class(atype_field)`) with:

* name-based uniqueness checks
* dynamic growth (`extend`)
* lookup by name (`find`)
* typed forwarding of `create_field`, `reallocate_field`, `remap_field`
* batch I/O across all registered fields
* destruction of both field objects and underlying shared memory windows

This gives models one place to manage all field lifecycles.

It also addresses a common problem from older-style code patterns still present
in parts of the codebase, where model-level operations (for example remapping
or NetCDF output) were written as long, duplicated lists of individual field
calls. Those patterns are easy to break by forgetting, duplicating, or
misplacing one field call. The registry replaces that with a single loop over
registered fields, making it both shorter and safer.

### Why model classes still store intrinsic Fortran arrays

Even with the field registry in place, concrete model implementations typically
still define their state variables as ordinary Fortran intrinsic arrays (for
example `integer` or `real(dp)` arrays) on the model type itself, e.g.:

```fortran
type, extends(atype_model) :: type_demo_model
  integer,  dimension(:), allocatable :: a
  real(dp), dimension(:), allocatable :: b
end type type_demo_model
```

A call to `create_field` uses the actual model array as input (for example:
`call demo_model%create_field( 'a', demo_model%a)`). This creates a field
object in the registry, allocates memory for `demo_model%a`, and associates the
field object's internal data pointer (`d_nih`) with that same memory.

This is useful not only for compatibility with older models, but mainly because
it keeps scientific/numerical code ergonomic. Model code can operate directly on
plain arrays, e.g.:

```fortran
demo_model%a = demo_model%b + 2
```

That direct style is valid and readable. In contrast, an expression like

```fortran
demo_model%fields%a%d_nih = demo_model%fields%b%d_nih + 2
```

is not a viable design target, because `d_nih` is not a member of
`atype_field` itself; it belongs to the dimension/type-specific concrete field
classes. Keeping arrays on the model and using the registry as a management
layer gives both: convenient math on model data and centralised/safe field
operations.
