# motrixsim.write.ActuatorDampingOverride

Module: [`motrixsim.write`](../modules/motrixsim.write.md)

A write source for damping overrides of selected actuators.

    None selects position and general actuators; velocity actuators are not eligible.

    Raises:
        ValueError: At compile time, if a selected actuator type does not support damping
            overrides (only position and general actuators do).

    Note:
        Per-instance values that are negative, NaN, or infinite are ignored during execution
        and keep the previous override.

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
| `__new__` | `(cls, selection: Optional[Any] = None) -> ActuatorDampingOverride` | Create a write source. See the class documentation for values and eligibility. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> ActuatorDampingOverride
```

Create a write source. See the class documentation for values and eligibility.

        Args:
            selection: Target entities.
                None selects eligible targets in model order. Explicit order is preserved.
                Names and indices must not be mixed; duplicate or ineligible targets are rejected.
                An empty list selects no targets.
