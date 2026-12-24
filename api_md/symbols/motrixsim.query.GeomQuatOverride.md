# motrixsim.query.GeomQuatOverride

Module: [`motrixsim.query`](../modules/motrixsim.query.md)

A query source for the effective local rotations of selected geoms.

    Quaternions use [qx, qy, qz, qw] order relative to the parent link.
    Uses the pose override when present, otherwise the authored orientation.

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
| `__new__` | `(cls, selection: Optional[Any] = None) -> GeomQuatOverride` | Create a geom query source. See the class documentation for the queried quantity. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> GeomQuatOverride
```

Create a geom query source. See the class documentation for the queried quantity.

        Args:
            selection: Target geoms.
                Omitted or None selects all geoms in model order.
                Explicit selections preserve order and allow duplicates.
                Names and indices must not be mixed. An empty list selects no geoms.
