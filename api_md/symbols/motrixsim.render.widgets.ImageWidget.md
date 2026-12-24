# motrixsim.render.widgets.ImageWidget

Module: [`motrixsim.render.widgets`](../modules/motrixsim.render.widgets.md)

## Properties

| Name | Type | Description |
|------|------|-------------|
| `image` | `Texture` | Deprecated alias of `texture`, kept for pre-refactor call sites. |
| `texture` | `Texture` |  |

### image

```python
image: Texture
```

Deprecated alias of `texture`, kept for pre-refactor call sites.

    Note:
        The widget stores a `Texture` now, so this returns the same object as ``texture``.

### texture

```python
texture: Texture
```

## Methods

| Name | Signature | Description |
|------|-----------|-------------|
| `remove` | `(self) -> None` | Remove the image widget from the render window. |
| `update` | `(self, texture: Optional[Texture] = None, layout: Optional[Layout] = None, *, image: Optional[Any] = None) -> None` | Update the image widget. |

### remove

```python
def remove(self) -> None
```

Remove the image widget from the render window.

        Note:
            After calling this method, the widget will be removed from the render window.
            Any further calls to `update()` on this object will result in an error.

### update

```python
def update(self, texture: Optional[Texture] = None, layout: Optional[Layout] = None, *, image: Optional[Any] = None) -> None
```

Update the image widget.

        Args:
            texture: New texture to display. If not provided,
                keeps the current texture.
            layout: New layout configuration. If not provided,
                keeps the current layout.
            image: Deprecated alias of ``texture``; pixel data is uploaded
                implicitly.

        Raises:
            TypeError: If ``texture`` is not a `Texture`; convert pixel data with
                ``Image.to_texture(app)`` first.
            InvalidArgumentError: If both ``texture`` and ``image`` are given, or if ``image`` is
                neither a `Texture` nor a pixel `Image`.
            RuntimeError: If the widget is invalid.

        Example:

        .. code:: python

            # Update with a new texture
            widget.update(texture=new_texture)
            # Update with a new layout
            widget.update(layout=new_layout)
            # Update both
            widget.update(texture=new_texture, layout=new_layout)
