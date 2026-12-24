# motrixsim.write.LinkCenterOfMassOverride

Module: [`motrixsim.write`](../modules/motrixsim.write.md)

A write source for center-of-mass overrides of selected links.

    Note:
        The center of mass is expressed in the link local frame. Any non-finite component
        keeps that target's previous override.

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
| `__new__` | `(cls, selection: Optional[Any] = None) -> LinkCenterOfMassOverride` | Create a link write source. See the class documentation for values. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> LinkCenterOfMassOverride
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
