# motrixsim.write.ActuatorKpOverride

Module: [`motrixsim.write`](../modules/motrixsim.write.md)

A write source for kp overrides of selected position actuators.

    None selects position actuators; explicit targets must be position actuators.

    Raises:
        ValueError: At compile time, if a selected actuator is not a position actuator.

    Note:
        A kp override writes both gain and stiffness. Per-instance values that are negative,
        NaN, or infinite are ignored during execution and keep the previous override.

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
| `__new__` | `(cls, selection: Optional[Any] = None) -> ActuatorKpOverride` | Create a write source. See the class documentation for values and eligibility. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> ActuatorKpOverride
```

Create a write source. See the class documentation for values and eligibility.

        Args:
            selection: Target entities.
                None selects eligible targets in model order. Explicit order is preserved.
                Names and indices must not be mixed; duplicate or ineligible targets are rejected.
                An empty list selects no targets.
