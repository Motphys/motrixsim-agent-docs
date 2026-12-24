# motrixsim.MeshAssetView

Module: [`motrixsim`](../modules/motrixsim.md)

An independent snapshot of one mesh asset in geometry coordinates.

    The NumPy arrays are writable. Editing them does not change the model.

## Properties

| Name | Type | Description |
|------|------|-------------|
| `coordinate_space` | `str` | The data is expressed in geometry coordinates after applying the mesh asset transform. |
| `name` | `str` | Authored mesh asset name. |
| `normals` | `Optional[numpy.typing.NDArray[numpy.float32]]` | Vertex normals as an `(N, 3)` array, or None if any part lacks normals. |
| `part_count` | `int` | Number of file-internal mesh parts combined into this view. |
| `part_names` | `list[str]` | File-internal part names in deterministic source order. |
| `positions` | `numpy.typing.NDArray[numpy.float32]` | Vertex positions as an `(N, 3)` array. |
| `tangents` | `Optional[numpy.typing.NDArray[numpy.float32]]` | Vertex tangents as an `(N, 4)` array, or None if any part lacks tangents. |
| `triangles` | `numpy.typing.NDArray[numpy.uint32]` | Triangle indices as an `(M, 3)` uint32 array. |
| `uvs` | `Optional[numpy.typing.NDArray[numpy.float32]]` | UV0 coordinates as an `(N, 2)` array, or None if any part lacks UVs. |

### coordinate_space

```python
coordinate_space: str
```

The data is expressed in geometry coordinates after applying the mesh asset transform.

### name

```python
name: str
```

Authored mesh asset name.

### normals

```python
normals: Optional[numpy.typing.NDArray[numpy.float32]]
```

Vertex normals as an `(N, 3)` array, or None if any part lacks normals.

### part_count

```python
part_count: int
```

Number of file-internal mesh parts combined into this view.

### part_names

```python
part_names: list[str]
```

File-internal part names in deterministic source order.

### positions

```python
positions: numpy.typing.NDArray[numpy.float32]
```

Vertex positions as an `(N, 3)` array.

### tangents

```python
tangents: Optional[numpy.typing.NDArray[numpy.float32]]
```

Vertex tangents as an `(N, 4)` array, or None if any part lacks tangents.

### triangles

```python
triangles: numpy.typing.NDArray[numpy.uint32]
```

Triangle indices as an `(M, 3)` uint32 array.

### uvs

```python
uvs: Optional[numpy.typing.NDArray[numpy.float32]]
```

UV0 coordinates as an `(N, 2)` array, or None if any part lacks UVs.
