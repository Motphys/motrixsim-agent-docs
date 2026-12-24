# motrixsim.write.GeomFrictionOverride

Module: [`motrixsim.write`](../modules/motrixsim.write.md)

A write source for friction overrides of selected geoms.

    Note:
        Friction components are ``[slide, spin, roll]``. Per-instance values that are
        negative, NaN, or infinite are ignored for that target,
        keeping its previous override.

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
| `__new__` | `(cls, selection: Optional[Any] = None) -> GeomFrictionOverride` | Create a geom write source. See the class documentation for values. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> GeomFrictionOverride
```

Create a geom write source. See the class documentation for values.

        Args:
            selection: Target geoms.
                None selects all geoms in model order. Explicit order is preserved.
                Names and indices must not be mixed; duplicate targets are rejected.

        Note:
            Each target uses the domain setter independently.
            Invalid targets keep their previous value; other targets and worlds continue.
