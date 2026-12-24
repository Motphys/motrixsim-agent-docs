# motrixsim.query.LinkPrincipalAxesOverride

Module: [`motrixsim.query`](../modules/motrixsim.query.md)

A query source for the effective principal axes of selected links.

    Reads the principal axes the high level stores for each link, the parameters
    `LinkInertiaOverride` synthesizes its tensor from. The same-named
    `motrixsim.write.LinkPrincipalAxesOverride` writes the value read here, and both
    select the same links by default.

    Note:
        The field shape is `(num_selected_links, 4)`, prefixed by `data.shape` for batched
        data. Components are the `[x, y, z, w]` quaternion that rotates principal-frame
        vectors into the link local frame, so that `I = R @ diag(I1, I2, I3) @ R.T` where
        column `i` of `R` is the axis of the moment `Ii` read by
        `LinkPrincipalMomentsOverride`. Without an override they are the compile-resolved
        axes, kept even when the moments are equal and the tensor alone no longer carries
        them; a principal axes write stores the normalized quaternion with its sign. The
        moments are therefore not re-ordered by this value, and a principal moments write
        does not change it.
        `None` selects all dynamic links in model order. Explicitly selected mocap or
        world-fixed links are rejected when the plan is compiled.
        Executing the query creates no override storage, does not step the simulation and
        does not run forward kinematics. Values are readable immediately after a write.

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
| `__new__` | `(cls, selection: Optional[Any] = None) -> LinkPrincipalAxesOverride` | Create a link query source. See the class documentation for the queried quantity and its default links. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> LinkPrincipalAxesOverride
```

Create a link query source. See the class documentation for the queried quantity and its default links.

        Args:
            selection: Target links.
                Omitted or None selects the default links of the source in model order, as the class documents.
                Explicit selections preserve order and allow duplicates.
                Names and indices must not be mixed. An empty list selects no links.
