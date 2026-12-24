# motrixsim.write.JointQuaternion

Module: [`motrixsim.write`](../modules/motrixsim.write.md)

A write source for the local orientation quaternions of selected ball joints.

    None selects ball joints; quaternion components use [qx, qy, qz, qw] order.

    Raises:
        ValueError: At compile time, if a selected joint is not a ball joint.

    Note:
        Quaternions are expected in ``[qx, qy, qz, qw]`` order in the joint-local
        reference frame and are normalized during execution; an instance whose quaternion
        is non-finite or zero-norm keeps its previous orientation. A quaternion write
        only updates the joint DoF positions; link poses are refreshed by the forward
        kinematics pass requested through ``compile_write(..., forward_kinematic=True)``.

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
| `__new__` | `(cls, selection: Optional[Any] = None) -> JointQuaternion` | Create a write source. See the class documentation for values and eligibility. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> JointQuaternion
```

Create a write source. See the class documentation for values and eligibility.

        Args:
            selection: Target entities.
                None selects eligible targets in model order. Explicit order is preserved.
                Names and indices must not be mixed; duplicate or ineligible targets are rejected.
                An empty list selects no targets.
