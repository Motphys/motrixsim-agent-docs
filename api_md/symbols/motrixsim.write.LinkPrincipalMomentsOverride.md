# motrixsim.write.LinkPrincipalMomentsOverride

Module: [`motrixsim.write`](../modules/motrixsim.write.md)

A write source for principal moments overrides of selected links.

    Note:
        The field shape is ``(num_selected_links, 3)`` with a leading ``data.shape``
        for batched data. Components are the actual principal moments of inertia
        ``[I1, I2, I3]`` about the current center of mass in mass times length squared,
        not mass-normalized, in the order that matches
        ``motrixsim.query.LinkPrincipalAxesOverride``: column ``i`` of the axes rotation
        is the axis of ``Ii``. The given order is stored as is. The principal axes, mass
        and center of mass are unchanged. Non-finite, non-positive moments or violations
        of the rigid-body triangle inequalities keep that target's previous moments.
        The next physics step uses the new inertia; inertial observations update on
        their next refresh. Default reset clears overrides; ``reset_overrides=False``
        preserves them. Selected-row and slice execution only affect selected
        instances. This source and ``LinkPrincipalAxesOverride`` write different
        parameters of the same inertia: both may target the same link in one program
        with independent validation, while the same parameter cannot be declared twice.

## Properties

| Name | Type | Description |
|------|------|-------------|
| `selection` | `Optional[list[Any]]` | Target links by name or index; None selects dynamic links in model order. |

### selection

```python
selection: Optional[list[Any]]
```

Target links by name or index; None selects dynamic links in model order.

## Methods

| Name | Signature | Description |
|------|-----------|-------------|
| `__new__` | `(cls, selection: Optional[Any] = None) -> LinkPrincipalMomentsOverride` | Create a link write source. See the class documentation for values. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> LinkPrincipalMomentsOverride
```

Create a link write source. See the class documentation for values.

        Args:
            selection: Target links.
                None selects dynamic links in model order. Explicit order is preserved.
                Names and indices must not be mixed; duplicate targets are rejected.

        Note:
            Each target uses the domain setter independently.
            Invalid targets keep their previous value; other targets and worlds continue.

        Raises:
            ValueError: If an explicit target is mocap or fixed to the world.
