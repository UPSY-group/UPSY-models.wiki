# Abstract models and fields

UPSY uses abstract Fortran classes to define a common interface for model components. The abstract type `atype_model` is the starting point, which stores (a pointer to) the model mesh, keeps track of any fields that are used by the model component, and provides procedures for memory management and model operation. UFEMISM defines extensions of this abstract type to create its various model components: ice dynamics, ocean, climate, SMB, etc. Each model component is defined as an abstract type that contains the variables and functionality that are common to all implementations of that model component. The specific implementations are defined as concrete extensions of the abstract model component typ, and contain the variables and functionality that are specific to that implementation. The memory management and model operation routines are defined as deferred procedures in the abstract model component type, ensuring that the API is consistent across the different implementations.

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
  allocate( self%H, self%u_3D, self%v_3D, self%mask_ice, self%T2m)
  ! Allocate stuff that is specific to each individual demo model implementation
  call self%allocate_demo_model(nz)
end subroutine demo_model%allocate
```


<sub id="fn-deferred"><b>1</b> Deferred procedures are a Fortran construct where only the procedure interface (its name, and the names and types of its in/output variables) is defined in the abstract type, while the actual function body is implemented in concrete extensions of that abstract type. This means that atype_demo_model_a and atype_demo_model_b are required by the compiler to contain procedures called allocate_demo_model, deallocate_demo_model, etc., with the exact list of in/output variables defined in the interface.</sub>