# motrixsim.write.GeomSizeOverride

Module: [`motrixsim.write`](../modules/motrixsim.write.md)

A write source for size overrides of geoms selected by names or indices.

    Note:
        Each row is ``[component0, component1, component2]``, interpreted by the instance's
        effective primitive selection. Per-instance values that are invalid for the effective
        selection (mesh/fixed selections, non-positive or non-finite required components) are
        ignored for that target, keeping all previous overrides.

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
| `__new__` | `(cls, selection: Optional[Any] = None) -> GeomSizeOverride` | Create a geom write source. See the class documentation for values. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> GeomSizeOverride
```

Create a geom write source. See the class documentation for values.

        Args:
            selection: Target geoms.
                None selects all geoms in model order. Explicit order is preserved.
                Names and indices must not be mixed; duplicate targets are rejected.

        Note:
            Each target uses the domain setter independently.
            Invalid targets keep their previous value; other targets and worlds continue.
