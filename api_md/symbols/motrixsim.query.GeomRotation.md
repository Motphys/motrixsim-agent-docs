# motrixsim.query.GeomRotation

Module: [`motrixsim.query`](../modules/motrixsim.query.md)

A query source for the world rotations of selected geoms.

    Quaternions use [qx, qy, qz, qw] order in world coordinates.
    Uses existing parent-link kinematics without refreshing forward kinematics.
    Position and rotation queries compose the current effective local pose.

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
| `__new__` | `(cls, selection: Optional[Any] = None) -> GeomRotation` | Create a geom query source. See the class documentation for the queried quantity. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> GeomRotation
```

Create a geom query source. See the class documentation for the queried quantity.

        Args:
            selection: Target geoms.
                Omitted or None selects all geoms in model order.
                Explicit selections preserve order and allow duplicates.
                Names and indices must not be mixed. An empty list selects no geoms.
