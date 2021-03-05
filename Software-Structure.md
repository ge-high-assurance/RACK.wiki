<!-- markdownlint-disable first-line-heading -->
<!-- markdownlint-disable line-length -->

The ontology has been expanded to capture elements of software structure such as
functions, variables, and classes. This part of the ontology is designed to be
extensible to suit the needs of TA1 and TA3 performers. The central notion is
that of a `COMPONENT`. A `COMPONENT` has a `COMPONENT_TYPE`, which is an open
enumeration (can be extended by TA1/TA3 performers). By default,
`COMPONENT_TYPE` contains the following variants:

- `SOURCE_FUNCTION`
- `BINARY_FUNCTION`
- `SOURCE_GLOBAL_VARIABLE`
- `BINARY_GLOBAL_VARIABLE`
- `BINARY_BASIC_BLOCK`
- `CLASS`
- `CLASS_METHOD`
- `CLASS_MEMBER_VARIABLE`
- `CLASS_CONSTRUCTOR`
- `MODULE`
- `NAMESPACE`

In addition to having a specified type, `COMPONENT`s have the following
relations:

- `name`
- `componentType`
- `valueType`: The type of this value, if applicable (e.g. for functions or variables).
- `instantiates`: What logical component (system) does this physical component (code) instantiate or implement?
- `definedIn`: Defining entity of this code structure. This could be a `CODE_FILE`, `LIBRARY`, etc.
- `mentions`: A component referenced by this one, e.g., a callee or variable being used.
- `subcomponentOf`: A structural sub-component, e.g., a function might be a subcomponent of module.
- `requirements`: Low-level requirements that apply to this component.
- `annotations`: Analysis annotations that apply to this component.
- `controlFlowsToUnconditionally`: Control flows from this component to the target unconditionally.
- `controlFlowsToConditionally`: Control flows from this component to the target conditionally.
