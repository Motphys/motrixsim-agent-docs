# motrixsim.render.RenderWidgets

Module: [`motrixsim.render`](../modules/motrixsim.render.md)

Widgets module for creating UI widgets in the render window.

## Methods

| Name | Signature | Description |
|------|-----------|-------------|
| `clear` | `(self) -> None` | Remove all widgets from the render window. |
| `create_camera_viewport` | `(self, camera: Camera, layout: Optional[Layout] = None, sim_world_index: int = 0, *, target_camera: Optional[Camera] = None) -> CameraViewport` | Create a camera viewport widget in the render window. |
| `create_image_widget` | `(self, texture: Optional[Texture] = None, layout: Optional[Layout] = None, *, target_camera: Optional[Camera] = None, image: Optional[Any] = None) -> ImageWidget` | Create an image widget in the render window. |

### clear

```python
def clear(self) -> None
```

Remove all widgets from the render window.

        Note:
            Despawns every widget previously created on this render app (camera
            viewports, image widgets). Useful when reusing a single render app
            across scenes, to drop the previous scene's overlays.

### create_camera_viewport

```python
def create_camera_viewport(self, camera: Camera, layout: Optional[Layout] = None, sim_world_index: int = 0, *, target_camera: Optional[Camera] = None) -> CameraViewport
```

Create a camera viewport widget in the render window.

        Note:
            This creates a camera viewport overlay that displays the output of a sensor camera.
            The layout parameters accept multiple formats:

                - String: "50px" for pixels, "50%" for percentage, "auto" for automatic
                - Number: Interpreted as pixels (e.g., 50 = 50px)

        Args:
            camera: The camera object to display in the viewport.
            target_camera: Camera on which to compose the widget.
                If omitted or None, uses the system camera; does not follow the active viewport.
            layout: The layout configuration for the viewport. If None,
                uses default layout (50px from top-left with 200x200 size).
            sim_world_index: The index of the simulation world. Default is 0.

        Example:

        .. code:: python

            renderer = motrixsim.render.RenderApp()
            renderer.launch(model)
            cameras = model.cameras
            # Create viewport with default layout
            vp = renderer.widgets.create_camera_viewport(cameras[0])
            # Create viewport with custom layout
            layout = motrixsim.render.Layout(left=50, top=50, width=400, height=300)
            vp = renderer.widgets.create_camera_viewport(cameras[0], layout=layout,
                target_camera=model.cameras.system_camera)
            # Create viewport with percentage-based layout
            layout = motrixsim.render.Layout(
                left="10%", top="10%", width="50%", height="50%"
            )
            vp = renderer.widgets.create_camera_viewport(cameras[1], sim_world_index=1,
                layout=layout, target_camera=model.cameras.system_camera)
            # Access camera properties
            print(f"Camera name: {vp.camera.name}")

### create_image_widget

```python
def create_image_widget(self, texture: Optional[Texture] = None, layout: Optional[Layout] = None, *, target_camera: Optional[Camera] = None, image: Optional[Any] = None) -> ImageWidget
```

Create an image widget in the render window.

        Note:
            This creates an image widget overlay that displays the specified image.
            The layout parameters accept multiple formats:
            - String: "50px" for pixels, "50%" for percentage, "auto" for automatic
            - Number: Interpreted as pixels (e.g., 50 = 50px)

        Args:
            texture: The texture to display in the widget.
            target_camera: Camera on which to compose the widget.
                If omitted or None, uses the system camera; does not follow the active viewport.
            layout: The layout configuration for the widget. If None,
                uses default layout (0px from top-left with automatic size).

        Example:

        .. code:: python

            import numpy as np

            renderer = motrixsim.render.RenderApp()
            renderer.launch(model)
            # From raw pixels, or from an image file
            texture = renderer.create_texture(np.zeros((128, 128, 4), dtype=np.uint8))
            texture = renderer.load_texture("path/to/image.png")
            # Create widget with default layout
            widget = renderer.widgets.create_image_widget(texture)
            # Create widget with custom layout
            layout = motrixsim.render.Layout(left=100, top=100, width=200, height=200)
            widget = renderer.widgets.create_image_widget(texture, layout=layout,
                target_camera=model.cameras.system_camera)
            # Update the widget
            widget.update(layout=new_layout)

        Note:
            ``image=`` is a deprecated alias of ``texture=``, kept for pre-refactor call sites. It
            also accepts pixel data (`Image`), which is uploaded implicitly; ``texture=`` stays
            strict and requires a `Texture`.

        Raises:
            TypeError: If ``texture`` is not a `Texture`; convert pixel data with
                ``Image.to_texture(app)`` first.
            InvalidArgumentError: If neither ``texture`` nor ``image`` is given, if both are given,
                or if ``image`` is neither a `Texture` nor a pixel `Image`.
