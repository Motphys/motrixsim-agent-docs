# motrixsim.write.BodyRotation

Module: [`motrixsim.write`](../modules/motrixsim.write.md)

A write source for the world rotations of selected floating bodies and mocaps.

    None selects all floating bodies and mocaps in body model order.

    Raises:
        ValueError: At compile time, if a selected body is neither a floating body nor a
            mocap.

    Note:
        Quaternions are expected in ``[qx, qy, qz, qw]`` order and are normalized during
        execution; an instance whose quaternion is non-finite or zero-norm keeps its
        previous rotation.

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
| `__new__` | `(cls, selection: Optional[Any] = None) -> BodyRotation` | Create a body write source. See the class documentation for values and eligibility. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> BodyRotation
```

Create a body write source. See the class documentation for values and eligibility.

        Args:
            selection: Target bodies.
                None selects eligible bodies in model order. Explicit order is preserved.
                Names and indices must not be mixed; duplicate or ineligible targets are rejected.
                An empty list selects no bodies.
