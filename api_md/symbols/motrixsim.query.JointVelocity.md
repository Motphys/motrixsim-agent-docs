# motrixsim.query.JointVelocity

Module: [`motrixsim.query`](../modules/motrixsim.query.md)

A query source for velocities of selected single-DoF joints.

    Every explicit target must have one position and one velocity DoF.

## Properties

| Name | Type | Description |
|------|------|-------------|
| `selection` | `Optional[list[Any]]` | list[str] \| list[int] \| None: Selected joints given by names or indices. |

### selection

```python
selection: Optional[list[Any]]
```

list[str] | list[int] | None: Selected joints given by names or indices.
    None selects eligible joints in model order.

## Methods

| Name | Signature | Description |
|------|-----------|-------------|
| `__new__` | `(cls, selection: Optional[Any] = None) -> JointVelocity` | Create a joint query source. See the class documentation for target eligibility. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> JointVelocity
```

Create a joint query source. See the class documentation for target eligibility.

        Args:
            selection: Target joints.
                Omitted or None selects eligible joints in model order.
                Explicit selections preserve order and allow duplicates.
                Every explicit target must be eligible; names and indices must not be mixed.
                An empty list or no eligible joints yields an empty field.
