# motrixsim.query.LinkRotation

Module: [`motrixsim.query`](../modules/motrixsim.query.md)

A query source for the world rotations of selected links.

    Rotations are quaternions in [qx, qy, qz, qw] order in world coordinates.
    `None` selects all links in model order.

## Properties

| Name | Type | Description |
|------|------|-------------|
| `selection` | `Optional[list[Any]]` | list[str] \| list[int] \| None: Selected links given by names or indices. |

### selection

```python
selection: Optional[list[Any]]
```

list[str] | list[int] | None: Selected links given by names or indices.
    None selects the default links of the source in model order; see the class documentation.

## Methods

| Name | Signature | Description |
|------|-----------|-------------|
| `__new__` | `(cls, selection: Optional[Any] = None) -> LinkRotation` | Create a link query source. See the class documentation for the queried quantity and its default links. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> LinkRotation
```

Create a link query source. See the class documentation for the queried quantity and its default links.

        Args:
            selection: Target links.
                Omitted or None selects the default links of the source in model order, as the class documents.
                Explicit selections preserve order and allow duplicates.
                Names and indices must not be mixed. An empty list selects no links.
