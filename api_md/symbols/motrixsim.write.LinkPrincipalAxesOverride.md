# motrixsim.write.LinkPrincipalAxesOverride

Module: [`motrixsim.write`](../modules/motrixsim.write.md)

A write source for principal axes overrides of selected links.

    Note:
        The field shape is ``(num_selected_links, 4)`` with a leading ``data.shape``
        for batched data. Components are the ``[x, y, z, w]`` quaternion that rotates
        principal-frame vectors into the link local frame, so that
        ``I = R @ diag(I1, I2, I3) @ R.T`` with column ``i`` of ``R`` the axis of the
        moment ``Ii`` of ``motrixsim.query.LinkPrincipalMomentsOverride``. The
        quaternion is normalized internally and stored with its sign (``q`` and ``-q``
        are both accepted). The principal moments, mass and center of mass are
        unchanged. A zero or non-finite quaternion keeps that target's previous axes.
        The next physics step uses the new inertia; inertial observations update on
        their next refresh. Default reset clears overrides; ``reset_overrides=False``
        preserves them. Selected-row and slice execution only affect selected
        instances. This source and ``LinkPrincipalMomentsOverride`` write different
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
| `__new__` | `(cls, selection: Optional[Any] = None) -> LinkPrincipalAxesOverride` | Create a link write source. See the class documentation for values. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> LinkPrincipalAxesOverride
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
