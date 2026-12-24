# motrixsim.query.LinkPrincipalMomentsOverride

Module: [`motrixsim.query`](../modules/motrixsim.query.md)

A query source for the effective principal moments of selected links.

    Reads the principal moments the high level stores for each link, the parameters
    `LinkInertiaOverride` synthesizes its tensor from. The same-named
    `motrixsim.write.LinkPrincipalMomentsOverride` writes the value read here, and both
    select the same links by default.

    Note:
        The field shape is `(num_selected_links, 3)`, prefixed by `data.shape` for batched
        data. Components are the actual principal moments `[I1, I2, I3]` about the current
        center of mass in mass times length squared, not mass-normalized, in the order
        that matches `LinkPrincipalAxesOverride`: column `i` of the axes rotation is the
        axis of `Ii`. Without an override they are the compile-resolved moments, kept in
        the compiled order; a principal moments write stores the given order. The moments
        are therefore not sorted, and a principal axes write does not change them.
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
| `__new__` | `(cls, selection: Optional[Any] = None) -> LinkPrincipalMomentsOverride` | Create a link query source. See the class documentation for the queried quantity and its default links. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> LinkPrincipalMomentsOverride
```

Create a link query source. See the class documentation for the queried quantity and its default links.

        Args:
            selection: Target links.
                Omitted or None selects the default links of the source in model order, as the class documents.
                Explicit selections preserve order and allow duplicates.
                Names and indices must not be mixed. An empty list selects no links.
