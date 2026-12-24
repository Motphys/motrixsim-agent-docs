# motrixsim.query.LinkCenterOfMassOverride

Module: [`motrixsim.query`](../modules/motrixsim.query.md)

A query source for the effective center of mass of selected links.

    Reads the center-of-mass override of the scene data when present, otherwise the model
    default, exactly like `Link.get_center_of_mass_override(data)`. The same-named
    `motrixsim.write.LinkCenterOfMassOverride` writes the value read here, and both select
    the same links by default.

    Note:
        The field shape is `(num_selected_links, 3)`, prefixed by `data.shape` for batched
        data. Components are `[x, y, z]` in the link-local frame, in the length unit of the
        model.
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
| `__new__` | `(cls, selection: Optional[Any] = None) -> LinkCenterOfMassOverride` | Create a link query source. See the class documentation for the queried quantity and its default links. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> LinkCenterOfMassOverride
```

Create a link query source. See the class documentation for the queried quantity and its default links.

        Args:
            selection: Target links.
                Omitted or None selects the default links of the source in model order, as the class documents.
                Explicit selections preserve order and allow duplicates.
                Names and indices must not be mixed. An empty list selects no links.
