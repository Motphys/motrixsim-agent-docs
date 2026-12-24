# motrixsim.query.LinkMassOverride

Module: [`motrixsim.query`](../modules/motrixsim.query.md)

A query source for the effective mass of selected links.

    Reads the mass override of the scene data when present, otherwise the model default,
    exactly like `Link.get_mass_override(data)`. The same-named
    `motrixsim.write.LinkMassOverride` writes the value read here, and both select the
    same links by default.

    Note:
        The field shape is `(num_selected_links,)`, prefixed by `data.shape` for batched
        data. Values use the mass unit of the model.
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
| `__new__` | `(cls, selection: Optional[Any] = None) -> LinkMassOverride` | Create a link query source. See the class documentation for the queried quantity and its default links. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> LinkMassOverride
```

Create a link query source. See the class documentation for the queried quantity and its default links.

        Args:
            selection: Target links.
                Omitted or None selects the default links of the source in model order, as the class documents.
                Explicit selections preserve order and allow duplicates.
                Names and indices must not be mixed. An empty list selects no links.
