# motrixsim.write.BodyPosition

Module: [`motrixsim.write`](../modules/motrixsim.write.md)

A write source for the world positions of selected floating bodies and mocaps.

    None selects all floating bodies and mocaps in body model order.

    Raises:
        ValueError: At compile time, if a selected body is neither a floating body nor a
            mocap.

    Note:
        A floating body position only updates the base DoF positions; the link poses are
        refreshed by the forward kinematics pass requested through
        ``compile_write(..., forward_kinematic=True)``. A mocap position takes effect
        directly.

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
| `__new__` | `(cls, selection: Optional[Any] = None) -> BodyPosition` | Create a body write source. See the class documentation for values and eligibility. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> BodyPosition
```

Create a body write source. See the class documentation for values and eligibility.

        Args:
            selection: Target bodies.
                None selects eligible bodies in model order. Explicit order is preserved.
                Names and indices must not be mixed; duplicate or ineligible targets are rejected.
                An empty list selects no bodies.
