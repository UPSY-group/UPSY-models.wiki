This page describes the field system in the main [UPSY-models](https://github.com/UPSY-group/UPSY-models) source tree, with focus on:

* `src/UPSY/fields`
* `src/UPSY/models`

The terminology below uses "class" in the Fortran OOP sense (derived types with inheritance and type-bound procedures).

## At a glance

The field API is structured in three layers:

1. **Field objects** (`atype_field` and concrete field types): metadata + grid/mesh context + data pointer + operations.
2. **Field registry** (`type_fields_registry`): owns and manages a heterogeneous collection of fields.
3. **Model base class** (`atype_model`): gives model components a standard interface to create, remap, reallocate, and I/O all their fields.

## Class hierarchy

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

## What each layer does

### 1) `atype_field`: common behavior for all field types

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

### 2) 2-D and 3-D abstract specialisations

* `atype_field_2D` is a structural split (no extra state).
* `atype_field_3D` adds one required object: `type_third_dimension`.

This split by rank (2-D versus 3-D), combined with the split by data type
(logical/integer/dp), exists for a practical Fortran reason: while polymorphic
declaration can in principle hide the data type of `d_nih` (for example via
`class(*)`), the rank cannot be delegated in the same way for the required
typed operations. In other words, the implementation still needs explicit
rank-specific and type-specific field classes.

`type_third_dimension` encapsulates the vertical/extra axis metadata (`name`, `n`, coordinate values, `units`) and can self-validate/create its dimension-variable pair in NetCDF files.

The singleton factory `third_dimension` (from `fields_dimensions.f90`) provides common dimensions:

* `third_dimension%ice_zeta(...)`
* `third_dimension%month()`
* `third_dimension%ocean_depth(...)`

### 3) Concrete field classes

There are six concrete classes, split by rank and data type:

* 2-D: `type_field_logical_2D`, `type_field_int_2D`, `type_field_dp_2D`
* 3-D: `type_field_logical_3D`, `type_field_int_3D`, `type_field_dp_3D`

Each holds a typed pointer `d_nih` to the actual hybrid shared/distributed memory array.

## Remapping and reallocation behavior

This is one of the most important functional distinctions.

### Reallocation (`reallocate`)

Implemented for all 2-D/3-D and all data types. It:

1. Reallocates the hybrid memory to match the new mesh partition.
2. Re-associates the field data pointer.
3. Updates stored grid pointer + parallel array info (`pai`).

For mesh fields, array bounds depend on Arakawa location:

* `a` grid -> vertex-owned (`pai_V`)
* `b` grid -> triangle-owned (`pai_Tri`)
* `c` grid -> edge-owned (`pai_E`)

### Remapping (`remap`)

* Logical and integer fields remap via the same generic route as reallocation.
* Double-precision (`dp`) fields have dedicated remapping routines:
  * convert hybrid memory to distributed arrays
  * call mesh-to-mesh remapping kernels
  * copy result back to hybrid memory

If `remap_method == 'reallocate'`, even `dp` fields skip interpolation and only resize/rebind.

## NetCDF I/O functionality

Every field can serialize itself with `write_to_netcdf` and `read_from_netcdf`.

Highlights:

* 3-D fields ensure the third-dimension definition exists and matches.
* Data are gathered to primary rank for writing, and distributed back on read.
* Grid-based and mesh-based field layouts are handled via separate dispatch paths.

At model level, restart I/O (`write_to_restart_file`, `read_from_restart_file`) simply delegates to the field registry after setting up/opening the NetCDF file.

## `type_fields_registry`: owning many fields safely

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
registered fields, making the code shorter, more consistent, and less prone to
human error.

## How models use the field system

### Base model class: `atype_model`

`atype_model` (in `models_basic.f90`) owns:

* model metadata (`name`, `region_name`)
* mesh pointer
* private field registry (`flds_reg`)

It exposes field-management APIs (`create_field`, `reallocate_field`, `remap_field`) that forward to the registry.

### Demo-model example from `src/UPSY/models/demo_model`

The demo model stack shows the intended pattern:

* `atype_demo_model_data` extends `atype_model` and stores shared data fields (`H`, `u_3D`, `v_3D`, `mask_ice`, `T2m`).
* `atype_demo_model` adds standard lifecycle methods (`allocate`, `deallocate`, `initialise`, `run`, `remap`) plus deferred model-specific hooks.
* `type_demo_model_a` and `type_demo_model_b` implement those hooks and add their own specific fields.

During `allocate`, demo models call `self%create_field(...)` for each variable, which:

1. allocates hybrid memory,
2. wraps it in the correct concrete field class,
3. registers it in the model's field registry.

During `remap`, they call `self%remap_field(mesh_new, field_name, pointer)` so each field is remapped/reallocated through the same central logic.

### Why model classes still store intrinsic Fortran arrays

Even with the field registry in place, concrete model implementations typically
still define their state variables as ordinary Fortran intrinsic arrays (for
example `integer` or `real(dp)` arrays) on the model type itself.

Conceptually, the pattern looks like:

```fortran
type, extends(atype_model) :: type_demo_model
  integer,  dimension(:), allocatable :: a
  real(dp), dimension(:), allocatable :: b
end type type_demo_model
```

Then model code registers these arrays as fields via `create_field` (for
example, in simplified form: `call demo_model%create_field('a', demo_model%a)`).
The call creates a field object in the registry, allocates the model array, and
associates the field object's internal data pointer (`d_nih`) with that same
memory.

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

## Practical implications for developers

* You generally do **not** instantiate field classes directly in model code.
* Use model-level `create_field` so fields are tracked by the registry.
* Pick `remap_method` intentionally:
  * interpolation method for conservative/accurate transfer of `dp` fields
  * `reallocate` for masks/labels or fields that should not be interpolated
* Always include `name`, `long_name`, and `units` when creating fields; the API enforces this.
* For 3-D fields, pass a valid `type_third_dimension` descriptor so restart I/O is self-describing and verifiable.
