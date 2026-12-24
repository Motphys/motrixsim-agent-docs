# motrixsim.ui.Image

Module: [`motrixsim.ui`](../modules/motrixsim.ui.md)

A mutable Image presentation embedded in a declaration or used as a standalone Viewer leaf.

## Methods

| Name | Signature | Description |
|------|-----------|-------------|
| `__new__` | `(cls, *, title: Optional[str] = None, width: Optional[float] = None, height: Optional[float] = None, fit_to_size: bool = True, keep_aspect_ratio: bool = True, toolbar: bool = True, texture: Optional[Texture] = None, image: Optional[Any] = None) -> Image` | Create a mutable Image presentation slot. |
| `__repr__` | `(self) -> str` |  |
| `set_image` | `(self, texture: Optional[Texture] = None, *, image: Optional[Any] = None) -> None` | Set or clear the image displayed by this slot. |

### __new__

```python
def __new__(cls, *, title: Optional[str] = None, width: Optional[float] = None, height: Optional[float] = None, fit_to_size: bool = True, keep_aspect_ratio: bool = True, toolbar: bool = True, texture: Optional[Texture] = None, image: Optional[Any] = None) -> Image
```

Create a mutable Image presentation slot.

        Args:
            title: Standalone Image View title. Only valid outside a declaration.
            width: Preferred slot width.
            height: Preferred slot height.
            fit_to_size: Standalone-only; stretch to fill the View. Defaults to True.
            keep_aspect_ratio: Preserve the source aspect ratio. Defaults to True.
            toolbar: Standalone-only; show the image toolbar initially. Defaults to True.
            texture: Initial texture. Bound when the owning app
                receives the content; `set_image` also works after binding.
            image: Deprecated alias of ``texture``; pixel
                data is uploaded when the owning app receives the content.

        Raises:
            TypeError: If ``texture`` is not a `Texture`; convert pixel data with
                ``Image.to_texture(app)`` first.
            InvalidArgumentError: If both ``texture`` and the deprecated ``image`` are given.
            ValueError: If ``width`` / ``height`` is not finite and positive, or if a
                declaration-only argument is used for a standalone View.

### __repr__

```python
def __repr__(self) -> str
```

### set_image

```python
def set_image(self, texture: Optional[Texture] = None, *, image: Optional[Any] = None) -> None
```

Set or clear the image displayed by this slot.

        Note:
            Requires a bound RenderApp: the texture must belong to this slot's RenderApp, otherwise
            the call is rejected at once. Later pixel changes through the same Texture appear after
            synchronization without calling set_image again. The slot retains only the resource
            handle. Pass None to clear the slot.

        Args:
            texture: The texture to display, or None to clear the slot.
            image: Deprecated alias of ``texture``; pixel data is
                uploaded implicitly.

        Raises:
            ReferenceError: If a Frame rebuild replaced this slot or its RenderApp was closed.
            TypeError: If ``texture`` is not a `Texture`; convert pixel data with
                ``Image.to_texture(app)`` first.
            InvalidArgumentError: If both ``texture`` and the deprecated ``image`` are given.
            RuntimeError: If the slot is not bound to a RenderApp yet, or when submitting a texture
                from another app.
