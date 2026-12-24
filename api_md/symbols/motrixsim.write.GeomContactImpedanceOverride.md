# motrixsim.write.GeomContactImpedanceOverride

Module: [`motrixsim.write`](../modules/motrixsim.write.md)

A write source for contact impedance profile overrides of selected geoms.

    Note:
        Each row is ``[d0, dmax, width, middle, power]``. All components must be finite,
        with `d0` in ``[0, 1]``, `dmax` in ``(0, 1]``, `width > 0`, `middle` in ``(0, 1)``,
        and `power >= 1`. Invalid rows or non-impedance contact models are ignored for that target, keeping previous effective values and spring coefficients.
        Geoms sharing a physics material slot share values within each instance; the
        last write wins. Explicit contact pairs use their own model and are unaffected.
        Overrides follow the same reset lifecycle as the direct geom setter.

## Properties

| Name | Type | Description |
|------|------|-------------|
| `selection` | `Optional[list[Any]]` | Target geoms by name or index; None selects all geoms in model order. |

### selection

```python
selection: Optional[list[Any]]
```

Target geoms by name or index; None selects all geoms in model order.

## Methods

| Name | Signature | Description |
|------|-----------|-------------|
| `__new__` | `(cls, selection: Optional[Any] = None) -> GeomContactImpedanceOverride` | Create a geom write source. See the class documentation for values. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> GeomContactImpedanceOverride
```

Create a geom write source. See the class documentation for values.

        Args:
            selection: Target geoms.
                None selects all geoms in model order. Explicit order is preserved.
                Names and indices must not be mixed; duplicate targets are rejected.

        Note:
            Each target uses the domain setter independently.
            Invalid targets keep their previous value; other targets and worlds continue.
