# motrixsim.render.Texture

Module: [`motrixsim.render`](../modules/motrixsim.render.md)

A GPU texture inside one ``RenderApp``.

    Note:
        A texture keeps the CPU pixel copy held by the app's image asset, so ``pixels`` stays
        readable for textures created through ``create_texture`` / ``to_texture``. The spatial
        layout (for example a per-instance atlas) comes from the app-side layout registry, not
        from the pixel container.

## Properties

| Name | Type | Description |
|------|------|-------------|
| `height` | `int` | Texture height in pixels. |
| `layout` | `str` | ``"single"`` for a regular texture, ``"atlas"`` for a per-instance texture. |
| `num_instances` | `int` | Number of instances stored in the texture (1 for regular textures). |
| `pixels` | `Any` | NDArray[byte]: Texture pixels as a numpy array. |
| `tile_size` | `Optional[tuple[int, int]]` | tuple[int, int] \| None: ``(width, height)`` of one atlas tile, or None for regular textures. |
| `width` | `int` | Texture width in pixels. |

### height

```python
height: int
```

Texture height in pixels.

### layout

```python
layout: str
```

``"single"`` for a regular texture, ``"atlas"`` for a per-instance texture.

### num_instances

```python
num_instances: int
```

Number of instances stored in the texture (1 for regular textures).

### pixels

```python
pixels: Any
```

NDArray[byte]: Texture pixels as a numpy array.

    Note:
        Regular textures return ``(height, width, channels)``. Per-instance atlas textures
        return ``(num_instances, tile_height, tile_width, channels)``.

        Texture pixels are colour-only (uint8, 3 or 4 channels). Depth and mask data has no
        texture-pixel meaning: upload it with ``Image.to_texture(app)`` for rendering, or read
        it back as an ``Image`` through ``download()``.

    Raise:
        PyIOError: If this texture does not hold colour pixels, or when ``download()`` is the
            right accessor for its format.
        PyKeyError: If the texture has been destroyed.

### tile_size

```python
tile_size: Optional[tuple[int, int]]
```

tuple[int, int] | None: ``(width, height)`` of one atlas tile, or None for regular textures.

### width

```python
width: int
```

Texture width in pixels.

## Methods

| Name | Signature | Description |
|------|-----------|-------------|
| `download` | `(self) -> Image` | Read the CPU copy back into `Image`. |
| `save_to_disk` | `(self, path: str) -> None` | Save this texture's pixels to disk. |

### download

```python
def download(self) -> Image
```

Read the CPU copy back into `Image`.

        Raise:
            PyIOError: If the CPU copy was dropped after upload.
            PyKeyError: If the texture has been destroyed.

### save_to_disk

```python
def save_to_disk(self, path: str) -> None
```

Save this texture's pixels to disk.

        Note:
            Equivalent to ``download().save_to_disk(path)``: colour textures keep their channels,
            while depth/mask formats become a normalised greyscale visualisation.

        Raise:
            PyIOError: If the CPU copy was dropped after upload, or if saving fails.
            PyKeyError: If the texture has been destroyed.
