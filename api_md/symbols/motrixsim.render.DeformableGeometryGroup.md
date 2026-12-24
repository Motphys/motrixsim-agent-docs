# motrixsim.render.DeformableGeometryGroup

Module: [`motrixsim.render`](../modules/motrixsim.render.md)

One semantic surface/region slice of the shared scene index buffer.

## Properties

| Name | Type | Description |
|------|------|-------------|
| `index_count` | `int` |  |
| `index_offset` | `int` |  |
| `region` | `Optional[str]` | Region within the surface. None selects the default draw item. |
| `surface` | `str` | Name of the deformable surface submitting this index range. |

### index_count

```python
index_count: int
```

### index_offset

```python
index_offset: int
```

### region

```python
region: Optional[str]
```

Region within the surface. None selects the default draw item.

### surface

```python
surface: str
```

Name of the deformable surface submitting this index range.

## Methods

| Name | Signature | Description |
|------|-----------|-------------|
| `__new__` | `(cls, surface: str, index_offset: int, index_count: int, *, region: Optional[str] = None) -> DeformableGeometryGroup` | Create one semantic surface/region group. |

### __new__

```python
def __new__(cls, surface: str, index_offset: int, index_count: int, *, region: Optional[str] = None) -> DeformableGeometryGroup
```

Create one semantic surface/region group.

        Note:
            The renderer resolves the group to its authored material and fixed draw slot.
            `region=None` selects the surface's default material.

        Args:
            surface: Producer-defined surface name.
            index_offset: First index used by this group.
            index_count: Number of indices used by this group.
            region: Producer-defined region name.
