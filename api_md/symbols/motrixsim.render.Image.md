# motrixsim.render.Image

Module: [`motrixsim.render`](../modules/motrixsim.render.md)

Pixel data: either CPU pixels or a GPU view.

    Note:
        `Image` belongs to no ``RenderApp``. It carries no texture layout and no upload policy.
        Use `to_texture(app)` to turn CPU pixels into a texture; GPU-backed data is consumed through
        `to_tensor()`.

## Properties

| Name | Type | Description |
|------|------|-------------|
| `format` | `str` | CPU pixel format (``"rgba8"``, ``"rgb8"``, ``"r32float"``, ``"r8"``, ``"r32uint"``), or |
| `height` | `int` | Image height in pixels. |
| `is_cpu` | `bool` | Whether the pixels live in CPU memory. |
| `pixels` | `Any` | NDArray: The CPU pixels, with dtype and shape following ``format``. |
| `width` | `int` | Image width in pixels. |

### format

```python
format: str
```

CPU pixel format (``"rgba8"``, ``"rgb8"``, ``"r32float"``, ``"r8"``, ``"r32uint"``), or
    ``"gpu"`` for GPU-backed data.

### height

```python
height: int
```

Image height in pixels.

    Raise:
        RuntimeError: If this image data is GPU-backed.

### is_cpu

```python
is_cpu: bool
```

Whether the pixels live in CPU memory.

### pixels

```python
pixels: Any
```

NDArray: The CPU pixels, with dtype and shape following ``format``.

    Note:
        ``format`` decides how to read the array:

        - ``"rgba8"``: ``(height, width, 4)`` uint8
        - ``"rgb8"``: ``(height, width, 3)`` uint8
        - ``"r8"``: ``(height, width)`` uint8
        - ``"r32float"``: ``(height, width)`` float32
        - ``"r32uint"``: ``(height, width)`` uint32

        ``"r32uint"`` is a segmentation capture: each pixel is a semantic id, with ``0`` for the
        background and ``geom_index + 1`` for the rest. The values are exact, so ids are not
        limited to 255. ``save_to_disk`` is a visualisation and does clamp them.

    Raise:
        RuntimeError: If this image data is GPU-backed.

### width

```python
width: int
```

Image width in pixels.

    Raise:
        RuntimeError: If this image data is GPU-backed.

## Methods

| Name | Signature | Description |
|------|-----------|-------------|
| `save_to_disk` | `(self, path: str) -> None` | Save the image to disk with the specified path. |
| `to_tensor` | `(self) -> Optional[Tensor]` | Convert to a DLPack intermediate object. |
| `to_texture` | `(self, app: RenderApp) -> Texture` | Upload these pixels to a texture in ``app``. |

### save_to_disk

```python
def save_to_disk(self, path: str) -> None
```

Save the image to disk with the specified path.

        Note:
            The saved file is a visualisation, not a data export. Depth is normalised by the
            frame's maximum depth, and segmentation ids become greyscale after being clamped into
            the 8-bit range; read ``pixels`` for the exact values.

        Raise:
            PyIOError: If the image is GPU-backed, has a non-colour format, or saving fails.

### to_tensor

```python
def to_tensor(self) -> Optional[Tensor]
```

Convert to a DLPack intermediate object.

        Note:
            Only GPU-backed image data exposes a zero-copy tensor view. CPU image data returns
            ``None`` instead of uploading implicitly, as does a GPU view whose export buffer is
            unavailable.

        Returns:
            Optional[Tensor]: A zero-copy tensor over the camera export buffer, or ``None``.

### to_texture

```python
def to_texture(self, app: RenderApp) -> Texture
```

Upload these pixels to a texture in ``app``.

        Note:
            The texture is created from the pixel format these bytes carry, including whether the
            colour channels are sRGB encoded.

        Args:
            app: The app that will own the texture.

        Raise:
            RuntimeError: If this image data is GPU-backed or ``app`` is closed.
