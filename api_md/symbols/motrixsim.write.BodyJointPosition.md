# motrixsim.write.BodyJointPosition

Module: [`motrixsim.write`](../modules/motrixsim.write.md)

A write source for the positions of selected single-DoF joints.

    None selects joints with exactly one position and one velocity DoF.

    Raises:
        ValueError: At compile time, if a selected joint does not have exactly one position
            and one velocity DoF.

    Note:
        A joint position write only updates the joint DoF positions; link poses are
        refreshed by the forward kinematics pass requested through
        ``compile_write(..., forward_kinematic=True)``. Floating base DoF are not joints
        and keep being written through `BodyPosition` and `BodyRotation`.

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
| `__new__` | `(cls, selection: Optional[Any] = None) -> BodyJointPosition` | Create a write source. See the class documentation for values and eligibility. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> BodyJointPosition
```

Create a write source. See the class documentation for values and eligibility.

        Args:
            selection: Target entities.
                None selects eligible targets in model order. Explicit order is preserved.
                Names and indices must not be mixed; duplicate or ineligible targets are rejected.
                An empty list selects no targets.
