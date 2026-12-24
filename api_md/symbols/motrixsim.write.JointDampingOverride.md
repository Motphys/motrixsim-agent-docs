# motrixsim.write.JointDampingOverride

Module: [`motrixsim.write`](../modules/motrixsim.write.md)

A write source for damping overrides of selected joints.

    None selects all joints in model order, with one scalar per joint.

    Note:
        A joint damping override replaces the per-joint damping coefficient used by the
        implicit damping force pipeline. Per-instance values that are negative, NaN, or
        infinite are ignored during execution and keep the previous override.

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
| `__new__` | `(cls, selection: Optional[Any] = None) -> JointDampingOverride` | Create a write source. See the class documentation for values and eligibility. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> JointDampingOverride
```

Create a write source. See the class documentation for values and eligibility.

        Args:
            selection: Target entities.
                None selects eligible targets in model order. Explicit order is preserved.
                Names and indices must not be mixed; duplicate or ineligible targets are rejected.
                An empty list selects no targets.
