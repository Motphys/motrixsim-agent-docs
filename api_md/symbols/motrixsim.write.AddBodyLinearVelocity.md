# motrixsim.write.AddBodyLinearVelocity

Module: [`motrixsim.write`](../modules/motrixsim.write.md)

A write source for world linear velocity increments of selected floating bodies.

    None selects all floating bodies; mocaps do not support velocity writes.

    Raises:
        ValueError: At compile time, if a selected body is not floating or is a mocap, or
            another field sets or adds linear velocity on the same body.

    Note:
        The field shape is ``(num_selected_bodies, 3)``. Each row contains world-frame
        ``[delta_vx, delta_vy, delta_vz]`` in m/s, added directly to the current linear
        velocity DoF without reading link kinematics or rotating the increment. This is a
        velocity kick, not a physical impulse; position, angular velocity and joint velocity
        are unchanged. The buffer is not consumed or cleared, so repeated executions with
        ``reset=False`` accumulate. With ``reset=True``, increments apply after reset.
        Link kinematics refresh only when ``forward_kinematic=True`` is requested.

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
| `__new__` | `(cls, selection: Optional[Any] = None) -> AddBodyLinearVelocity` | Create a body write source. See the class documentation for values and eligibility. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> AddBodyLinearVelocity
```

Create a body write source. See the class documentation for values and eligibility.

        Args:
            selection: Target bodies.
                None selects eligible bodies in model order. Explicit order is preserved.
                Names and indices must not be mixed; duplicate or ineligible targets are rejected.
                An empty list selects no bodies.
