# motrixsim.DeformableSceneSource

Module: [`motrixsim`](../modules/motrixsim.md)

Independent snapshot of a Model's deformable build sources.

    Flex resources and instances use the MSD authoring types. Editing this
    snapshot leaves the Model unchanged, and the snapshot outlives its Model.

## Properties

| Name | Type | Description |
|------|------|-------------|
| `bodies` | `list` | list[msd.DeformableBody]: Instances with placement, physical material, mass and collision |
| `coupling_method` | `Optional[CouplingMethod]` | Scene-wide two-way coupling strategy, or None when disabled. |
| `flexes` | `dict` | dict[str, msd.Flex]: Geometry resources indexed by instance flex references. |
| `mpm` | `Optional[MpmBuildOptions]` | Scene-wide MPM build options, or None when omitted from the world. |

### bodies

```python
bodies: list
```

list[msd.DeformableBody]: Instances with placement, physical material, mass and collision
    settings.

### coupling_method

```python
coupling_method: Optional[CouplingMethod]
```

Scene-wide two-way coupling strategy, or None when disabled.

### flexes

```python
flexes: dict
```

dict[str, msd.Flex]: Geometry resources indexed by instance flex references.

### mpm

```python
mpm: Optional[MpmBuildOptions]
```

Scene-wide MPM build options, or None when omitted from the world.
