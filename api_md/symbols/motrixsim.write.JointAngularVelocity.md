# motrixsim.write.JointAngularVelocity

Module: [`motrixsim.write`](../modules/motrixsim.write.md)

A write source for the local angular velocities of selected ball joints.

    None selects ball joints; values are joint-local angular velocity vectors.

    Raises:
        ValueError: At compile time, if a selected joint is not a ball joint.

    Note:
        Angular velocities are expressed in the joint-local reference frame and stored
        directly as the joint's velocity DoF values.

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
| `__new__` | `(cls, selection: Optional[Any] = None) -> JointAngularVelocity` | Create a write source. See the class documentation for values and eligibility. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> JointAngularVelocity
```

Create a write source. See the class documentation for values and eligibility.

        Args:
            selection: Target entities.
                None selects eligible targets in model order. Explicit order is preserved.
                Names and indices must not be mixed; duplicate or ineligible targets are rejected.
                An empty list selects no targets.
