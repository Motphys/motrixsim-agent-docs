# motrixsim.write.LinkExternalWrench

Module: [`motrixsim.write`](../modules/motrixsim.write.md)

A persistent world-frame force and torque input about each selected link's effective COM.

    Components are ``[Fx, Fy, Fz, Tx, Ty, Tz]`` in N and N·m, not impulses. Values overwrite
    previous inputs and persist across every physics substep until overwritten, zeroed or reset.

    Note:
        Non-finite wrenches keep that target's previous input; other targets continue.
        Temporary add forces sum with this input for one step only. Reset clears persistent
        inputs even with reset_overrides=False. Writing does not reset state or refresh FK.
        The program buffer is reusable and not consumed by execute.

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
| `__new__` | `(cls, selection: Optional[Any] = None) -> LinkExternalWrench` | Create a link write source. See the class documentation for values. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> LinkExternalWrench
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
