# motrixsim.query.ActuatorForceRangeOverride

Module: [`motrixsim.query`](../modules/motrixsim.query.md)

A query source for the effective output force or torque bounds of selected actuators.

    Reads the force range override of the scene data when present, otherwise the model
    default, exactly like `Actuator.get_force_range_override(data)`. The same-named
    `motrixsim.write.ActuatorForceRangeOverride` writes the value read here.

    Note:
        The field shape is `(num_selected_actuators, 2)`, prefixed by `data.shape` for batched
        data. Each row is an inclusive `[lower, upper]` pair in the force or torque unit of
        the actuator; unlimited output reads `[-inf, inf]`.
        `None` selects the actuators that have a low actuator mapping, in model order,
        including unbounded actuators. An actuator without a mapping, such as a free-joint
        actuator whose every block is filtered out, has no readable force range: it is
        skipped by the default selection and rejected when selected explicitly. The
        same-named write source keeps such actuators in its default rows, so the default
        rows correspond one to one only when every actuator is mapped; for a strict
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
| `__new__` | `(cls, selection: Optional[Any] = None) -> ActuatorForceRangeOverride` | Create an actuator query source. See the class documentation for the queried quantity and its default actuators. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> ActuatorForceRangeOverride
```

Create an actuator query source. See the class documentation for the queried quantity and its default actuators.

        Args:
            selection: Target actuators.
                Omitted or None selects the eligible actuators of the source in model order, as the class documents.
                Explicit selections preserve order and allow duplicates.
                Every explicit target must be eligible; names and indices must not be mixed.
                An empty list selects no actuators.
