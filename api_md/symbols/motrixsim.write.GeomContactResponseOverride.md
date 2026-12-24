# motrixsim.write.GeomContactResponseOverride

Module: [`motrixsim.write`](../modules/motrixsim.write.md)

A write source for contact response overrides of selected geoms.

    Note:
        Each row is ``[timeconst, dampratio]`` with both components finite and positive.
        The MJCF compiler mapping (`w = 1 / (timeconst * dampratio)`, `k = w^2`,
        `d = 2 * w * dampratio`) replaces only the spring, not the impedance profile.
        Invalid rows, conversion overflow or underflow (frequency, stiffness, and damping
        must stay finite and strictly positive), and non-impedance contact models are
        ignored for that target, keeping previous effective values.
        Time constants are not clamped to
        the timestep; callers are responsible for stability. The response getter returns
        ``[2 / d, -1]`` for springs not representable as finite positive response values,
        including ``[float('inf'), -1]`` when undamped. That diagnostic sentinel is not
        valid setter input; direct-form springs must be authored at model compilation.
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
| `__new__` | `(cls, selection: Optional[Any] = None) -> GeomContactResponseOverride` | Create a geom write source. See the class documentation for values. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> GeomContactResponseOverride
```

Create a geom write source. See the class documentation for values.

        Args:
            selection: Target geoms.
                None selects all geoms in model order. Explicit order is preserved.
                Names and indices must not be mixed; duplicate targets are rejected.

        Note:
            Each target uses the domain setter independently.
            Invalid targets keep their previous value; other targets and worlds continue.
