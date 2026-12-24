# motrixsim.write.GeomPoseOverride

Module: [`motrixsim.write`](../modules/motrixsim.write.md)

A write source for local pose overrides of geoms selected by names or indices.

    Note:
        Each row is ``[x, y, z, i, j, k, w]``: a translation followed by a quaternion that
        is normalized internally. Per-instance rows with a non-finite translation or a
        non-finite / zero-norm quaternion keep that target's previous pose; other targets continue.

## Properties

| Name | Type | Description |
|------|------|-------------|
| `selection` | `Optional[list[Any]]` | Target geoms by name or index; None selects all geoms in model order. |

### selection

```python
selection: Optional[list[Any]]
```

Target geoms by name or index; None selects all geoms in model order.

## Methods

| Name | Signature | Description |
|------|-----------|-------------|
| `__new__` | `(cls, selection: Optional[Any] = None) -> GeomPoseOverride` | Create a geom write source. See the class documentation for values. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> GeomPoseOverride
```

Create a geom write source. See the class documentation for values.

        Args:
            selection: Target geoms.
                None selects all geoms in model order. Explicit order is preserved.
                Names and indices must not be mixed; duplicate targets are rejected.

        Note:
            Each target uses the domain setter independently.
            Invalid targets keep their previous value; other targets and worlds continue.
