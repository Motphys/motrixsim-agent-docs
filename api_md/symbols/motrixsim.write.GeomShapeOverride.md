# motrixsim.write.GeomShapeOverride

Module: [`motrixsim.write`](../modules/motrixsim.write.md)

A write source for shape overrides of geoms selected by names or indices.

    Note:
        Each row is ``[shape_ordinal, variant, size0, size1, size2]``: the ``Shape``
        ordinal (sphere 0, cylinder 1, capsule 2, cuboid 3, ellipsoid 4, mesh 7), the mesh
        variant set-local ordinal used by mesh rows (``-1`` on primitive rows), and the
        primitive size applied atomically with the switch (ignored by mesh rows; component
        semantics follow the selected primitive). This is the plan-level joint form: a
        shape switch never depends on a separate size field's application order, and cannot
        be silently rejected for carrying an invalid size. Per-instance rows that are
        invalid for the geom (unsupported ordinals, mesh rows without a valid variant,
        non-switchable geoms selecting a non-mesh shape, primitive sizes that remain
        invalid for the selected shape) are ignored for that target,
        keeping all previous selections.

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
| `__new__` | `(cls, selection: Optional[Any] = None) -> GeomShapeOverride` | Create a geom write source. See the class documentation for values. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> GeomShapeOverride
```

Create a geom write source. See the class documentation for values.

        Args:
            selection: Target geoms.
                None selects all geoms in model order. Explicit order is preserved.
                Names and indices must not be mixed; duplicate targets are rejected.

        Note:
            Each target uses the domain setter independently.
            Invalid targets keep their previous value; other targets and worlds continue.
