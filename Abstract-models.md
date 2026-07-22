# Abstract models

UPSY uses abstract Fortran classes to define a common interface for model components, while leaving the actual implementation to concrete child classes. UFEMISM builds on this pattern for many of its submodels. The main idea is that the rest of the code can talk to a model through a stable abstract type, without needing to know which specific implementation is being used.

## The base class in UPSY

The root of this pattern is `atype_model`, defined in `src/UPSY/models/models_basic.f90`. This abstract type stores metadata such as the model name and region name, a pointer to the current mesh, and a field registry. It also provides generic helper routines for common jobs such as creating fields, reallocating them, remapping them to a new mesh, reading and writing restart files, and testing equality.

The most important design feature is the standard model lifecycle. Abstract models in UPSY expose the same broad sequence of operations:

* allocate
* deallocate
* initialise
* run
* remap

For each of these, the base class provides the part that is common to all models, while the model-specific part is supplied by the child class. This keeps the structure of different models consistent, and makes it much easier to write reusable tooling around them.

An important part of this shared infrastructure is the built-in `fields` functionality in `atype_model`. Instead of each concrete model having to manually handle the bookkeeping for its data arrays, the base class provides generic routines to create fields of different types and dimensions, register their metadata, reallocate them when needed, remap them to a new mesh, and include them in restart-file I/O. In practice, this means that any model derived from `atype_model` can use the same field-management machinery for things like 2-D and 3-D logical, integer, or floating-point variables, while keeping the concrete model code focused on the actual physics or numerics.

## The two-layer pattern: data and behaviour

In practice, UPSY and UFEMISM often split a model family into two abstract layers.

The first layer is a data-oriented abstract type that extends `atype_model` and contains the fields that should be visible to other parts of the code. The second layer is another abstract type that extends that data type and adds shared behaviour plus deferred procedures that each concrete implementation must define.

This is easiest to see in the demo model example:

* `atype_model` in `src/UPSY/models/models_basic.f90`
* `atype_demo_model_data` in `src/UPSY/models/demo_model/demo_model_data.f90`
* `atype_demo_model` in `src/UPSY/models/demo_model/demo_model_basic.f90`
* `type_demo_model_a` and `type_demo_model_b` in `src/UPSY/models/demo_model/demo_model_a.f90` and `src/UPSY/models/demo_model/demo_model_b.f90`

The `atype_demo_model_data` layer contains fields that are common to all demo models and that other code may want to access directly, such as `H`, `u_3D`, `v_3D`, `mask_ice`, and `T2m`. The `atype_demo_model` layer then adds the common procedures `allocate_demo_model`, `deallocate_demo_model`, `initialise_demo_model`, `run_demo_model`, and `remap_demo_model`, while still leaving the final concrete `allocate`, `deallocate`, `initialise`, `run`, and `remap` procedures deferred.

The following diagram shows how these layers build on top of each other:

```mermaid
flowchart TB
	A["atype_model<br/>UPSY base class<br/>metadata, mesh, field registry,<br/>field management, restart I/O"] --> B["atype_demo_model_data<br/>shared demo-model data<br/>H, u_3D, v_3D, mask_ice, T2m"]
	B --> C["atype_demo_model<br/>shared demo-model behaviour<br/>allocate_demo_model<br/>deallocate_demo_model<br/>initialise_demo_model<br/>run_demo_model<br/>remap_demo_model"]
	C --> D["type_demo_model_a<br/>concrete implementation A<br/>adds till_friction_angle"]
	C --> E["type_demo_model_b<br/>concrete implementation B<br/>adds beta_sq"]

	F["Caller code"] --> C
	G["create_demo_model factory"] --> D
	G --> E
	G --> H["class(atype_demo_model)<br/>polymorphic handle"]
	H --> C

	I["UFEMISM component families"] --> J["atype_ocean_model_data"]
	I --> K["atype_ice_geometry_model_data"]
	I --> L["atype_SMB_model_data"]
	I --> M["atype_calving_model_data"]
	I --> N["atype_climate_model_data"]

	A --> J
	A --> K
	A --> L
	A --> M
	A --> N
```

## The demo model as an example

The demo model is mainly there to show how this architecture is meant to be used.

Both `demo_model_a` and `demo_model_b` share the same common demo-model state and helper routines, but each adds one field and one specific implementation:

* `type_demo_model_a` adds `till_friction_angle`
* `type_demo_model_b` adds `beta_sq`

Their methods follow the same pattern. Each concrete routine first calls the common routine from the parent abstract class, and then performs the implementation-specific work. For example, both variants call the shared demo-model allocation and remapping logic, and then allocate or remap only their own additional field.

The `run` routine also shows how concrete implementations can differ while still respecting the same interface. In demo model `a`, running the model increments `H` by `dH`. In demo model `b`, running the model sets `H` to `H_new`. The caller can still interact with both through the same abstract interface.

## Polymorphism and factory creation

The module `src/UPSY/models/demo_model/demo_model.f90` provides a small factory routine, `create_demo_model`, which allocates either `type_demo_model_a` or `type_demo_model_b` behind an abstract handle of type `class(atype_demo_model)`. This is a useful pattern in larger models as well: the code that chooses a scheme can be isolated in one place, while the rest of the program works with the abstract parent type.

This polymorphic usage is also tested explicitly in the UPSY unit tests in `src/UPSY/validation/unit_tests/models/ut_demo_model.f90`, where both concrete demo models are created, run, remapped, written to restart files, and compared again after restart using abstract class handles.

## How UFEMISM uses the same idea

UFEMISM reuses the same abstract-model approach for many of its component families. For example, there are abstract data types such as `atype_ocean_model_data`, `atype_ice_geometry_model_data`, `atype_SMB_model_data`, `atype_calving_model_data`, and `atype_climate_model_data`, each extending `atype_model`. This allows different physical parameterisations or schemes to share the same broad interface and lifecycle, while keeping their implementation details separate.

In other words, UPSY provides the general machinery for model objects, field management, remapping, and restart handling, while UFEMISM uses that machinery to organise concrete ice-sheet model components.

## Why this is useful

This abstraction pattern has a few practical advantages:

* it enforces a consistent lifecycle across very different model components
* it makes concrete schemes interchangeable through a shared parent type
* it keeps common infrastructure in one place instead of duplicating it in every model
* it makes testing easier, because both concrete and abstract usage can be exercised directly
* it helps separate reusable UPSY infrastructure from UFEMISM-specific physics

## In short

The abstract models in UPSY are not just a coding convenience; they are the mechanism that lets common infrastructure and concrete model physics remain cleanly separated. The demo model is a compact example of the pattern: UPSY defines the shared skeleton, the abstract demo-model classes define the family interface, and the concrete `a` and `b` versions provide the actual behaviour.