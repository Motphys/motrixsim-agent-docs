# motrixsim.query.ActuatorKpOverride

Module: [`motrixsim.query`](../modules/motrixsim.query.md)

A query source for the effective kp of selected position actuators.

    Reads the kp override of the scene data when present, otherwise the model default,
    exactly like `PositionActuator.get_kp_override(data)`. The same-named
    `motrixsim.write.ActuatorKpOverride` writes the value read here.

    Note:
        The field shape is `(num_selected_actuators,)`, prefixed by `data.shape` for batched
        data.
        `None` selects the position actuators that have a low actuator mapping, in model
        order. An actuator without a mapping, such as a free-joint position actuator whose
        every block is filtered out, is skipped by the default selection and rejected when
        selected explicitly, like an actuator of another type. The same-named write source
        keeps unmapped position actuators in its default rows, so the default rows
        correspond one to one only when every position actuator is mapped; for a strict
        pairing select the same readable targets explicitly.
        Executing the query creates no override storage, does not step the simulation and
        does not run forward kinematics. Values are readable immediately after a write.

## Properties

| Name | Type | Description |
|------|------|-------------|
| `selection` | `Optional[list[Any]]` | list[str] \| list[int] \| None: Selected actuators given by names or indices, or `None` for the eligible actuators of this source in model order; see the class documentation. |

### selection

```python
selection: Optional[list[Any]]
```

list[str] | list[int] | None: Selected actuators given by names or indices, or `None` for the eligible actuators of this source in model order; see the class documentation.

## Methods

| Name | Signature | Description |
|------|-----------|-------------|
| `__new__` | `(cls, selection: Optional[Any] = None) -> ActuatorKpOverride` | Create an actuator query source. See the class documentation for the queried quantity and its default actuators. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> ActuatorKpOverride
```

Create an actuator query source. See the class documentation for the queried quantity and its default actuators.

        Args:
            selection: Target actuators.
                Omitted or None selects the eligible actuators of the source in model order, as the class documents.
                Explicit selections preserve order and allow duplicates.
                Every explicit target must be eligible; names and indices must not be mixed.
                An empty list selects no actuators.
