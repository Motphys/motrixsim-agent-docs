# motrixsim.write.JointArmatureOverride

Module: [`motrixsim.write`](../modules/motrixsim.write.md)

A write source for armature overrides of selected joints.

    None selects all joints in model order, with one scalar per joint.

    Note:
        Each joint occupies one scalar, including multi-DoF joints. An override replaces
        the joint armature used by subsequent physics steps. For each instance, all values
        in this field must be non-negative and finite; otherwise the entire field is skipped
        without changing any armature. Other fields and instances are independent. A requested
        reset still runs before validation and is not rolled back.

## Properties

| Name | Type | Description |
|------|------|-------------|
| `selection` | `Optional[list[Any]]` | Targets by name or index; None selects eligible targets in model order. |

### selection

```python
selection: Optional[list[Any]]
```

Targets by name or index; None selects eligible targets in model order.
    See the class documentation for eligibility.

## Methods

| Name | Signature | Description |
|------|-----------|-------------|
| `__new__` | `(cls, selection: Optional[Any] = None) -> JointArmatureOverride` | Create a write source. See the class documentation for values and eligibility. |

### __new__

```python
def __new__(cls, selection: Optional[Any] = None) -> JointArmatureOverride
```

Create a write source. See the class documentation for values and eligibility.

        Args:
            selection: Target entities.
                None selects eligible targets in model order. Explicit order is preserved.
                Names and indices must not be mixed; duplicate or ineligible targets are rejected.
                An empty list selects no targets.
