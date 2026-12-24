# motrixsim.query.LinkRotationMatrix

Module: [`motrixsim.query`](../modules/motrixsim.query.md)

A query source for the world rotation matrices of selected links.

    Note:
        Each matrix maps link-local column vectors to world vectors: `v_world = R @ v_local`.
        The field shape is `(num_selected_links, 3, 3)`, prefixed by `data.shape` for batched
        data, including a length-one link axis for a single selection. Scalars use
        `real_dtype()` and each matrix occupies nine row-major buffer components
        `[R00, R01, R02, R10, R11, R12, R20, R21, R22]`.
        Reads the same kinematic snapshot as `LinkRotation`, without advancing simulation
        or running forward kinematics. Step and explicit forward kinematics refresh that
        snapshot. Reset or explicit DoF writes without forward kinematics leave both queries
        on the previous snapshot; use `reset(..., forward_kinematic=True)` to refresh at reset.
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
| `__new__` | `(cls, selection: Optional[Any] = None) -> LinkRotationMatrix` | Create a link query source. See the class documentation for the queried quantity and its default links. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> LinkRotationMatrix
```

Create a link query source. See the class documentation for the queried quantity and its default links.

        Args:
            selection: Target links.
                Omitted or None selects the default links of the source in model order, as the class documents.
                Explicit selections preserve order and allow duplicates.
                Names and indices must not be mixed. An empty list selects no links.
