# motrixsim.query.GeomShapeOrdinal

Module: [`motrixsim.query`](../modules/motrixsim.query.md)

A query source for the effective shape ordinals of selected geoms.

    Reports Shape ordinals: sphere 0, cylinder 1, capsule 2, cuboid 3, ellipsoid 4,
    infinite plane 5, height field 6, mesh 7, plane 8. Mesh variants report 7.

## Properties

| Name | Type | Description |
|------|------|-------------|
| `selection` | `Optional[list[Any]]` | list[str] \| list[int] \| None: Selected geoms given by names or indices. |

### selection

```python
selection: Optional[list[Any]]
```

list[str] | list[int] | None: Selected geoms given by names or indices.
    None selects all geoms in model order.

## Methods

| Name | Signature | Description |
|------|-----------|-------------|
| `__new__` | `(cls, selection: Optional[Any] = None) -> GeomShapeOrdinal` | Create a geom query source. See the class documentation for the queried quantity. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> GeomShapeOrdinal
```

Create a geom query source. See the class documentation for the queried quantity.

        Args:
            selection: Target geoms.
                Omitted or None selects all geoms in model order.
                Explicit selections preserve order and allow duplicates.
                Names and indices must not be mixed. An empty list selects no geoms.
