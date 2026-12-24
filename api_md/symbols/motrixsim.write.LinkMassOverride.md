# motrixsim.write.LinkMassOverride

Module: [`motrixsim.write`](../modules/motrixsim.write.md)

A write source for mass overrides of selected links.

    Note:
        A mass override does not scale the inertia tensor about the center of mass.
        Non-positive, NaN, or infinite values keep that target's previous override.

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
| `__new__` | `(cls, selection: Optional[Any] = None) -> LinkMassOverride` | Create a link write source. See the class documentation for values. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> LinkMassOverride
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
