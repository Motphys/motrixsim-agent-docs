# motrixsim.write.GeomActiveOverride

Module: [`motrixsim.write`](../modules/motrixsim.write.md)

A write source for the active flags of geoms selected by names or indices.

    Note:
        Each row holds one flag; values ``> 0.5`` activate the geom for the instance and
        everything else deactivates it (no collision, ray hit, or rendering). The flag
        applies to every geom, including non-switchable shapes, and keeps the recorded
        shape/size/pose for re-enable.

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
| `__new__` | `(cls, selection: Optional[Any] = None) -> GeomActiveOverride` | Create a geom write source. See the class documentation for values. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> GeomActiveOverride
```

Create a geom write source. See the class documentation for values.

        Args:
            selection: Target geoms.
                None selects all geoms in model order. Explicit order is preserved.
                Names and indices must not be mixed; duplicate targets are rejected.

        Note:
            Each target uses the domain setter independently.
            Invalid targets keep their previous value; other targets and worlds continue.
