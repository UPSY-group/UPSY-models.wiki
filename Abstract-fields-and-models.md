# Abstract models and fields

UPSY uses abstract Fortran classes to define a common interface for model components. The abstract type `atype_model` is the starting point, which stores (a pointer to) the model mesh, keeps track of any fields that are used by the model component, and provides procedures for memory management and model operation. UFEMISM defines extensions of this abstract type to create its various model components: ice dynamics, ocean, climate, SMB, etc. Each model component is defined as an abstract type that contains the variables and functionality that are common to all implementations of that model component. The specific implementations are defined as concrete extensions of the abstract model component type, and contain the variables and functionality that are specific to that implementation. The memory management and model operation routines are defined as deferred procedures in the abstract model component type, ensuring that the API is consistent across the different implementations.

## Demo model example

An example implementation can be be found in [`src/UPSY/models/demo_model/`](https://github.com/UPSY-group/UPSY-models/tree/main/src/UPSY/models/demo_model). Here, the `demo_model` represents one of UFEMISM's model components (ice dynamics, SMB, climate, etc.), with two implementations, `demo_model_a` and `demo_model_b`, comparable to e.g. the `prescribed` and `IMAU-ITM` SMB models. The class diagram describing these different classes looks like this:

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

The first thing we notice is that the demo model is separated into the data-only class `atype_demo_model_data`, and the extension `atype_demo_model` which adds the procedures. The reason for this is that most model components require access to variables from other model components in order to run: the SMB model needs data from the climate model, the ice dynamics model needs data from the SMB, BMB, and bed geometry models, etc. Separating the data of a model component into a base class prevents circular dependencies (e.g. when the climate matrix model and the IMAU-ITM SMB model need access to each others data).

## Standard procedures for model memory management and operation

The abstract model component type atype_demo_model defines a few procedures that make up the interface through which the model component should be operated by UFEMISM:

* `allocate`: allocate hybrid distributed/shared memory for all the model's data components on the current model mesh
* `deallocate`: free up all the memory
* `initialise`: set variables to appropriate initial values
* `run`: perform a single time step or leg of the model component
* `remap`: remap all the variables of the model component to a new mesh

For most model components, these five procedures are sufficient. For model components that are only meant to group related variables (e.g. the ice_geometrymodel), the run procedure might not be necessary.

## Regular and deferred procedures

We notice that atype_demo_model defines the standard procedures as regular procedures, but also defines `deferred`<sup><a href="#fn-deferred">1</a></sup> versions of those procedures, which have their names extended with _demo_model, e.g. `allocate_demo_model`. The user calls the standard procedures in the same manner regardless of which demo model implementation is actually used:

```fortran
call demo_model%allocate  ( region_name, mesh, nz)
call demo_model%initialise( H0, till_friction_angle_uniform, beta_sq_uniform)
call demo_model%run       ( H_new, dH)
```

These first call the corresponding routines defined in `atype_model`, which perform the operations that are common to all models. Then they perform the operations that are common to all demo models, and lastly they call the deferred procedures, which contain the things that are specific to each individual demo model implementation, e.g.:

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


<sub id="fn-deferred"><b>1</b> Deferred procedures are a Fortran construct where only the procedure interface (its name, and the names and types of its in/output variables) is defined in the abstract type, while the actual function body is implemented in concrete extensions of that abstract type. This means that atype_demo_model_a and atype_demo_model_b are required by the compiler to contain procedures called allocate_demo_model, deallocate_demo_model, etc., with the exact list of in/output variables defined in the interface.</sub>

## Field system in UPSY

The field system is implemented mainly in:

* `src/UPSY/fields`
* `src/UPSY/models`

The field API is structured in three layers:

1. **Field objects** (`atype_field` and concrete field types): metadata + grid/mesh context + data pointer + operations.
2. **Field registry** (`type_fields_registry`): owns and manages a heterogeneous collection of fields.
3. **Model base class** (`atype_model`): gives model components a standard interface to create, remap, reallocate, and I/O all their fields.

This extends the abstract-model pattern above: models keep their standard
`allocate/deallocate/initialise/run/remap` lifecycle, while the field registry
centralises the repeated per-field operations inside that lifecycle.

### Field class hierarchy

```mermaid
classDiagram

  class atype_model {
    +allocate_model(region_name, mesh)
    +deallocate_model()
    +initialise_model()
    +run_model()
    +remap_model(mesh_new)
    +create_field(...)
    +reallocate_field(...)
    +remap_field(...)
    +write_to_restart_file(...)
    +read_from_restart_file(...)
    -flds_reg: type_fields_registry
  }

  class type_fields_registry {
    +create_field(...)
    +reallocate_field(...)
    +remap_field(...)
    +write_to_netcdf(...)
    +read_from_netcdf(...)
    +find(name)
    +destroy()
    +items(:): type_field_box
  }

  class atype_field {
    +operator==(other)
    +reallocate(...)
    +remap(...)
    +write_to_netcdf(...)
    +read_from_netcdf(...)
    +set_name/long_name/units/remap_method(...)
    +set_grid/set_Arakawa_grid/set_pai(...)
    +name/long_name/units/remap_method()
    +grid/Arakawa_grid/pai()
    +print_info()
  }

  class atype_field_2D
  class atype_field_3D {
    +set_third_dimension(...)
    +third_dimension()
  }

  class type_field_logical_2D {+d_nih(:)}
  class type_field_int_2D     {+d_nih(:)}
  class type_field_dp_2D      {+d_nih(:)}
  class type_field_logical_3D {+d_nih(:,:)}
  class type_field_int_3D     {+d_nih(:,:)}
  class type_field_dp_3D      {+d_nih(:,:)}

  class type_third_dimension {
    +name
    +n
    +val(:)
    +units
    +create_dim_and_var_in_netcdf(...)
    +is_dim_and_var_in_netcdf(...)
  }

  class type_third_dimension_factory {
    +ice_zeta(...)
    +month()
    +ocean_depth(...)
  }

  atype_model *-- type_fields_registry : owns
  type_fields_registry *-- atype_field : boxed polymorphic items

  atype_field <|-- atype_field_2D
  atype_field <|-- atype_field_3D

  atype_field_2D <|-- type_field_logical_2D
  atype_field_2D <|-- type_field_int_2D
  atype_field_2D <|-- type_field_dp_2D

  atype_field_3D <|-- type_field_logical_3D
  atype_field_3D <|-- type_field_int_3D
  atype_field_3D <|-- type_field_dp_3D

  atype_field_3D *-- type_third_dimension : has
  type_third_dimension_factory --> type_third_dimension : creates
```

### What the field layers do

#### `atype_field`: common behavior for all field types

Defined in `fields_basic.f90`, this is the abstract base type for all fields.

It provides:

* **Metadata**: `name`, `long_name`, `units`, `remap_method`
* **Spatial context**:
  * parent grid/mesh pointer (`type_grid` or `type_mesh`)
  * Arakawa staggering (`a`, `b`, `c`)
  * parallel ownership info (`pai`)
* **Memory handle**: MPI shared-memory window pointer (`w`)
* **Core operations**:
  * equality testing (`operator(==)`)
  * `reallocate` (change size/layout on a new mesh)
  * `remap` (interpolate/reproject to a new mesh, where applicable)
  * NetCDF write/read
  * diagnostics (`print_info`, bounds)

#### 2-D and 3-D abstract specialisations

* `atype_field_2D` is a structural split (no extra state).
* `atype_field_3D` adds one required object: `type_third_dimension`.

This split by rank (2-D versus 3-D), combined with the split by data type
(logical/integer/dp), exists for a practical Fortran reason: while polymorphic
declaration can in principle hide the data type of `d_nih` (for example via
`class(*)`), its rank cannot be delegated in the same way for the required
typed operations. In other words, the implementation still needs explicit
rank-specific and type-specific field classes.

`type_third_dimension` encapsulates the vertical/extra axis metadata (`name`, `n`, coordinate values, `units`) and can self-validate/create its dimension-variable pair in NetCDF files.

The singleton factory `third_dimension` (from `fields_dimensions.f90`) provides common dimensions:

* `third_dimension%ice_zeta(...)`
* `third_dimension%month()`
* `third_dimension%ocean_depth(...)`

#### Concrete field classes

There are six concrete classes, split by rank and data type:

* 2-D: `type_field_logical_2D`, `type_field_int_2D`, `type_field_dp_2D`
* 3-D: `type_field_logical_3D`, `type_field_int_3D`, `type_field_dp_3D`

Each holds a typed pointer `d_nih` to the actual hybrid shared/distributed memory array.

### Remapping and reallocation behavior

#### Reallocation (`reallocate`)

Implemented for all 2-D/3-D and all data types. It:

1. Reallocates the hybrid memory to match the new mesh partition.
2. Re-associates the field data pointer.
3. Updates stored grid pointer + parallel array info (`pai`).

For mesh fields, array bounds depend on Arakawa location:

* `a` grid -> vertex-owned (`pai_V`)
* `b` grid -> triangle-owned (`pai_Tri`)
* `c` grid -> edge-owned (`pai_E`)

#### Remapping (`remap`)

* Logical and integer fields remap via the same generic route as reallocation.
* Double-precision (`dp`) fields have dedicated remapping routines:
  * convert hybrid memory to distributed arrays
  * call mesh-to-mesh remapping kernels
  * copy result back to hybrid memory

If `remap_method == 'reallocate'`, even `dp` fields skip interpolation and only resize/rebind.

### NetCDF I/O functionality

Every field can serialize itself with `write_to_netcdf` and `read_from_netcdf`.

Highlights:

* 3-D fields ensure the third-dimension definition exists and matches.
* Data are gathered to primary rank for writing, and distributed back on read.
* Grid-based and mesh-based field layouts are handled via separate dispatch paths.

At model level, restart I/O (`write_to_restart_file`, `read_from_restart_file`) simply delegates to the field registry after setting up/opening the NetCDF file.

### `type_fields_registry`: owning many fields safely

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

### Practical implications for developers

* You generally do **not** instantiate field classes directly in model code.
* Use model-level `create_field` so fields are tracked by the registry.
* Pick `remap_method` intentionally:
  * interpolation method for conservative/accurate transfer of `dp` fields
  * `reallocate` for masks/labels or fields that should not be interpolated
* Always include `name`, `long_name`, and `units` when creating fields; the API enforces this.
* For 3-D fields, pass a valid `type_third_dimension` descriptor so restart I/O is self-describing and verifiable.