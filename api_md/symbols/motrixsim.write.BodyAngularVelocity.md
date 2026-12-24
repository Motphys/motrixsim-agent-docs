# motrixsim.write.BodyAngularVelocity

Module: [`motrixsim.write`](../modules/motrixsim.write.md)

A write source for the world angular velocities of selected floating bodies.

    None selects all floating bodies; mocaps do not support velocity writes.

    Raises:
        ValueError: At compile time, if a selected body is a mocap or is neither a floating
            body nor a mocap.

    Note:
        World angular velocities are stored as local angular velocities; the conversion uses
        the rotation already written by earlier fields of the same program, so declaring
        rotation before angular velocity applies both values consistently.

## Properties

| Name | Type | Description |
|------|------|-------------|
| `selection` | `Optional[list[Any]]` | Targets by name or index; None selects eligible bodies in model order. |

### selection

```python
selection: Optional[list[Any]]
```

Targets by name or index; None selects eligible bodies in model order.
    See the class documentation for whether mocap bodies are supported.

## Methods

| Name | Signature | Description |
|------|-----------|-------------|
| `__new__` | `(cls, selection: Optional[Any] = None) -> BodyAngularVelocity` | Create a body write source. See the class documentation for values and eligibility. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> BodyAngularVelocity
```

Create a body write source. See the class documentation for values and eligibility.

        Args:
            selection: Target bodies.
                None selects eligible bodies in model order. Explicit order is preserved.
                Names and indices must not be mixed; duplicate or ineligible targets are rejected.
                An empty list selects no bodies.
