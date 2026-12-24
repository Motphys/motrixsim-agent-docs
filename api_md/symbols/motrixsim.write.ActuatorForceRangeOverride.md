# motrixsim.write.ActuatorForceRangeOverride

Module: [`motrixsim.write`](../modules/motrixsim.write.md)

A write source for force range overrides of selected actuators.

    None selects all actuators, including unbounded actuators.

    Raises:
        ValueError: At compile time, if a target is missing, out of range, or duplicated.

    Note:
        The field shape is ``(num_selected_actuators, 2)``. Both bounds must be finite and
        lower must not exceed upper. An invalid pair is ignored atomically for its actuator
        and instance, retaining the previous bounds. Unbounded actuators may acquire bounds;
        reset with reset_overrides=True restores model defaults, including unlimited output.

## Properties

| Name | Type | Description |
|------|------|-------------|
| `selection` | `Optional[list[Any]]` | Targets by name or index; None selects eligible targets in model order. |

### selection

```python
selection: Optional[list[Any]]
```

Targets by name or index; None selects eligible targets in model order.
    See the class documentation for eligibility.

## Methods

| Name | Signature | Description |
|------|-----------|-------------|
| `__new__` | `(cls, selection: Optional[Any] = None) -> ActuatorForceRangeOverride` | Create a write source. See the class documentation for values and eligibility. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> ActuatorForceRangeOverride
```

Create a write source. See the class documentation for values and eligibility.

        Args:
            selection: Target entities.
                None selects eligible targets in model order. Explicit order is preserved.
                Names and indices must not be mixed; duplicate or ineligible targets are rejected.
                An empty list selects no targets.
