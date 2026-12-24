# motrixsim.Link

Module: [`motrixsim`](../modules/motrixsim.md)

The Link object represents a kinematic link in the scene.

    This class provides access to the properties and state of a kinematic link in the scene.
    It allows you to retrieve information about the link's name, index, joint indices, number of
    joints, and the joints associated with the link.

## Properties

| Name | Type | Description |
|------|------|-------------|
| `body` | `Body` | The body this link belongs to. |
| `center_of_mass` | `numpy.typing.NDArray[numpy.float32]` | Get the center of mass of the link in the link local frame. |
| `children` | `list[Link]` | The direct child links of this link. |
| `geoms` | `list[Geom]` | The geometries directly attached to this link. |
| `index` | `int` | The index of the link in the `motrixsim.SceneModel.links`. |
| `inertia` | `numpy.typing.NDArray[numpy.float32]` | The compiled inertia tensor about the default COM in the link local frame. |
| `joint_indices` | `list[int]` | The joint indices of this link in the `motrixsim.SceneModel.joints`. |
| `local_pose` | `numpy.typing.NDArray[numpy.float32]` | The initial local pose of the link relative to its parent link or world. |
| `mass` | `float` | Get the mass of the link in the model. |
| `model` | `SceneModel` | The scene model that this link belongs to. |
| `name` | `Optional[str]` | The name of the link. Must be unique within the scene. |
| `num_joints` | `int` | The number of joints associated with this link. |
| `parent` | `Optional[Link]` | The parent link of this link. |

### body

```python
body: Body
```

The body this link belongs to.

    Returns:
        Body: The body that owns this link.

### center_of_mass

```python
center_of_mass: numpy.typing.NDArray[numpy.float32]
```

Get the center of mass of the link in the link local frame.

    Returns:
        NDArray[float]: shape = (3,). The center of mass position

### children

```python
children: list[Link]
```

The direct child links of this link.

    Returns:
        List[Link]: A list of direct child link objects.

### geoms

```python
geoms: list[Geom]
```

The geometries directly attached to this link.

    Returns:
        List[Geom]: A list of geometry objects whose parent link is this link.

### index

```python
index: int
```

The index of the link in the `motrixsim.SceneModel.links`.

### inertia

```python
inertia: numpy.typing.NDArray[numpy.float32]
```

The compiled inertia tensor about the default COM in the link local frame.

    Returns:
        NDArray[float]: An independent array of shape (6,), ordered as
            [Ixx, Iyy, Izz, Ixy, Ixz, Iyz]. Values are actual, not mass-normalized,
            inertia components in mass times length squared.

    Note:
        Reads Model defaults without SceneData and is unaffected by instance overrides.

### joint_indices

```python
joint_indices: list[int]
```

The joint indices of this link in the `motrixsim.SceneModel.joints`.

    Returns:
        List[int]: The size of the list must be equal to `num_joints`

### local_pose

```python
local_pose: numpy.typing.NDArray[numpy.float32]
```

The initial local pose of the link relative to its parent link or world.

    Returns:
        NDArray[float]: Shape: ``(7,)``. The pose is represented with
            `[x, y, z, i, j, k, w]` format.

### mass

```python
mass: float
```

Get the mass of the link in the model.

    Returns:
        Real: The mass of the link.

### model

```python
model: SceneModel
```

The scene model that this link belongs to.

### name

```python
name: Optional[str]
```

The name of the link. Must be unique within the scene.

    Returns:
        Optional[str]: The name of the link, or "None" if not set.

### num_joints

```python
num_joints: int
```

The number of joints associated with this link.

    Returns:
        int: number of joints associated with this link.

### parent

```python
parent: Optional[Link]
```

The parent link of this link.

    Returns:
        Optional[Link]: The parent link, or "None" if this link is a root link.

## Methods

| Name | Signature | Description |
|------|-----------|-------------|
| `add_external_force` | `(self, data: SceneData, force: numpy.typing.NDArray[numpy.float32] \| Sequence[numpy.float32], point: Optional[numpy.typing.NDArray[numpy.float32] \| Sequence[numpy.float32]] = None, local: bool = True) -> None` | Add an external force to the link. |
| `add_external_torque` | `(self, data: SceneData, torque: numpy.typing.NDArray[numpy.float32] \| Sequence[numpy.float32], local: bool = True) -> None` | Add an external torque to the link. |
| `get_angular_velocity` | `(self, data: SceneData) -> numpy.typing.NDArray[numpy.float32]` | Get the world angular velocity of the link. |
| `get_center_of_mass_override` | `(self, data: SceneData) -> numpy.typing.NDArray[numpy.float32]` | Get the center of mass override of the link in the link local frame. |
| `get_inertia_override` | `(self, data: SceneData) -> numpy.typing.NDArray[numpy.float32]` | Get the effective inertia tensor about the center of mass in the link local frame. |
| `get_joint` | `(self, index: int) -> Optional[Joint]` | Get the joint at the specified index if the link has multiple joints. |
| `get_linear_velocity` | `(self, data: SceneData) -> numpy.typing.NDArray[numpy.float32]` | Get the world linear velocity of the link. |
| `get_mass_override` | `(self, data: SceneData) -> numpy.typing.NDArray[numpy.float32]` | Get the overrided mass of the link in the scene data. |
| `get_pose` | `(self, data: SceneData) -> numpy.typing.NDArray[numpy.float32]` | Get the world pose of the link. |
| `get_position` | `(self, data: SceneData) -> numpy.typing.NDArray[numpy.float32]` | Get the world position of the link. |
| `get_rotation` | `(self, data: SceneData) -> numpy.typing.NDArray[numpy.float32]` | Get the world rotation of the link as a quaternion (i, j, k, w). |
| `get_rotation_mat` | `(self, data: SceneData) -> numpy.typing.NDArray[numpy.float32]` | Get the world rotation matrix of the link. |
| `joints` | `(self) -> list[Joint]` | The joints associated with this link. |
| `set_center_of_mass_override` | `(self, data: SceneData, center_of_mass: numpy.typing.NDArray[numpy.float32] \| Sequence[numpy.float32]) -> None` | Override the center of mass of the link. |
| `set_external_wrench` | `(self, data: SceneData, wrench: numpy.typing.NDArray[numpy.float32] \| Sequence[numpy.float32]) -> None` | Overwrite the persistent world-frame wrench about this link's effective center of mass. |
| `set_inertia_override` | `(self, data: SceneData, inertia: numpy.typing.NDArray[numpy.float32] \| Sequence[numpy.float32]) -> None` | Override the inertia tensor about the center of mass in the link local frame. |
| `set_mass_override` | `(self, data: SceneData, mass: numpy.typing.NDArray[numpy.float32] \| Sequence[numpy.float32]) -> None` | Override the mass of the link. |
| `set_principal_inertia_override` | `(self, data: SceneData, principal_moments: Optional[numpy.typing.NDArray[numpy.float32] \| Sequence[numpy.float32]] = None, principal_axes: Optional[numpy.typing.NDArray[numpy.float32] \| Sequence[numpy.float32]] = None) -> None` | Override the principal moments and/or the principal axes of this link about the center of |

### add_external_force

```python
def add_external_force(self, data: SceneData, force: numpy.typing.NDArray[numpy.float32] | Sequence[numpy.float32], point: Optional[numpy.typing.NDArray[numpy.float32] | Sequence[numpy.float32]] = None, local: bool = True) -> None
```

Add an external force to the link.

        Args:
            data: The scene data to modify.
            force: The force vector.
                - Shape: ``(*data.shape, 3)``: Per-batch force vectors
            point: Application point.
                - Shape: ``(*data.shape, 3)``: Per-batch points
            local: Whether the force and point are in local coordinates. Default: True.

        Note:
            The force is applied at the specified point in link coordinates.
            If point is None, force is applied at the link's center of mass.
            Forces applied to mocap-type links will be ignored.
            This input is additive and cleared at the end of the next physics step, including
            the first substep of step_n. It sums with the independent persistent wrench input.

### add_external_torque

```python
def add_external_torque(self, data: SceneData, torque: numpy.typing.NDArray[numpy.float32] | Sequence[numpy.float32], local: bool = True) -> None
```

Add an external torque to the link.

        Args:
            data: The scene data to modify.
            torque: The torque vector.
                - Shape: ``(*data.shape, 3)``: Per-batch torque vectors
            local: Whether the torque is in local coordinates. Default: True.

        Note:
            Torques applied to mocap-type links will be ignored.
            This input is additive and cleared at the end of the next physics step, including
            the first substep of step_n. It sums with the independent persistent wrench input.

### get_angular_velocity

```python
def get_angular_velocity(self, data: SceneData) -> numpy.typing.NDArray[numpy.float32]
```

Get the world angular velocity of the link.

        Args:
            data: The scene data to query.

        Returns:
            NDArray[float]: Shape: ``(*data.shape, 3)``. The last axis is the angular velocity with
                `[wx, wy, wz]` format.

### get_center_of_mass_override

```python
def get_center_of_mass_override(self, data: SceneData) -> numpy.typing.NDArray[numpy.float32]
```

Get the center of mass override of the link in the link local frame.

        Args:
            data: The scene data to query.
        Returns:
           NDArray[float]: Shape: ``(*data.shape, 3)``. The center of mass override value.

### get_inertia_override

```python
def get_inertia_override(self, data: SceneData) -> numpy.typing.NDArray[numpy.float32]
```

Get the effective inertia tensor about the center of mass in the link local frame.

        Args:
            data: The scene data to query.

        Returns:
            NDArray[float]: Shape: ``(*data.shape, 6)``. The actual, non-mass-normalized inertia
                tensor about the current center of mass, ordered as
                ``[Ixx, Iyy, Izz, Ixy, Ixz, Iyz]``.

### get_joint

```python
def get_joint(self, index: int) -> Optional[Joint]
```

Get the joint at the specified index if the link has multiple joints.

        Args:
            index: The local index of the joint.

        Returns:
            Optional[Joint]: The joint object, or "None" if not found.

### get_linear_velocity

```python
def get_linear_velocity(self, data: SceneData) -> numpy.typing.NDArray[numpy.float32]
```

Get the world linear velocity of the link.

        Args:
            data: The scene data to query.

        Returns:
            NDArray[float]: Shape: ``(*data.shape, 3)``. The last axis is the linear velocity with
                `[vx, vy, vz]` format.

### get_mass_override

```python
def get_mass_override(self, data: SceneData) -> numpy.typing.NDArray[numpy.float32]
```

Get the overrided mass of the link in the scene data.

        Args:
            data: The scene data to query.
        Returns:
           NDArray[float]: shape = (1,). The mass override value.

### get_pose

```python
def get_pose(self, data: SceneData) -> numpy.typing.NDArray[numpy.float32]
```

Get the world pose of the link.

        Args:
            data: The scene data to query.

        Returns:
            NDArray[float]: Shape: ``(*data.shape, 7)``. Each pose is represented as a 7 elements
                with `[x, y, z, i, j, k, w]` format.

### get_position

```python
def get_position(self, data: SceneData) -> numpy.typing.NDArray[numpy.float32]
```

Get the world position of the link.

        Args:
            data: The scene data to query.

        Returns:
            NDArray[float]: Shape: ``(*data.shape, 3)``.

### get_rotation

```python
def get_rotation(self, data: SceneData) -> numpy.typing.NDArray[numpy.float32]
```

Get the world rotation of the link as a quaternion (i, j, k, w).

        Args:
            data: The scene data to query.

        Returns:
            NDArray[float]: A numpy array with shape `(*data.shape, 4)`.

### get_rotation_mat

```python
def get_rotation_mat(self, data: SceneData) -> numpy.typing.NDArray[numpy.float32]
```

Get the world rotation matrix of the link.

        Args:
            data: The scene data to query.

        Returns:
            NDArray[float]: A numpy array with shape `(*data.shape, 3, 3)`.

### joints

```python
def joints(self) -> list[Joint]
```

The joints associated with this link.

        Returns:
            List[Joint]: A list of joint objects.

### set_center_of_mass_override

```python
def set_center_of_mass_override(self, data: SceneData, center_of_mass: numpy.typing.NDArray[numpy.float32] | Sequence[numpy.float32]) -> None
```

Override the center of mass of the link.

        Args:
            data: The scene data to modify.
            center_of_mass: The new center of mass.
                - Shape (3,): Single center of mass value applied to all batches
                - Shape: ``(*data.shape, 3)``: Per-batch center of mass vectors

        Note:
            If the center_of_mass components are not finite (NaN or infinity), or the link is
            mocap type, or the link is fixed to world, the override will be ignored.

        Raises:
            ValueError: If the data belongs to a different model.

### set_external_wrench

```python
def set_external_wrench(self, data: SceneData, wrench: numpy.typing.NDArray[numpy.float32] | Sequence[numpy.float32]) -> None
```

Overwrite the persistent world-frame wrench about this link's effective center of mass.

        Args:
            data: Instance data to modify.
            wrench: Components ``[Fx, Fy, Fz, Tx, Ty, Tz]`` in N and N·m,
                with shape ``(*data.shape, 6)``. These are forces/torques, not impulses.

        Raises:
            ValueError: If the link is mocap or fixed to the world.

        Note:
            The input persists across step and step_n until overwritten, explicitly zeroed,
            or the instance is reset, independently of reset_overrides. Non-finite values
            preserve that instance's previous wrench. Temporary add inputs sum with this input
            for one step. No state reset or forward kinematics is performed by this setter.

### set_inertia_override

```python
def set_inertia_override(self, data: SceneData, inertia: numpy.typing.NDArray[numpy.float32] | Sequence[numpy.float32]) -> None
```

Override the inertia tensor about the center of mass in the link local frame.

        Deprecated alias kept for source compatibility: use
        `set_principal_inertia_override` instead. It will be removed in the next major
        version.

        Args:
            data: The scene data to modify.
            inertia: The actual, non-mass-normalized inertia tensor components,
                ordered as ``[Ixx, Iyy, Izz, Ixy, Ixz, Iyz]``.
                - Shape (6,): Single tensor applied to all batches
                - Shape: ``(*data.shape, 6)``: Per-batch tensors

        Note:
            Each instance's tensor is decomposed once into principal moments and axes and written
            through the principal path. Invalid tensors (non-finite, non-positive principal
            moments or violations of the rigid-body triangle inequalities) are ignored per batch
            instance. A tensor alone cannot recover the original principal axes when principal
            moments repeat: the stored moments and axes
        (`motrixsim.query.LinkPrincipalMomentsOverride`     / `LinkPrincipalAxesOverride`) only
        reconstruct the tensor in that case.

        Raises:
            ValueError: If the data belongs to a different model or a shape does not match the data.

### set_mass_override

```python
def set_mass_override(self, data: SceneData, mass: numpy.typing.NDArray[numpy.float32] | Sequence[numpy.float32]) -> None
```

Override the mass of the link.

        Args:
            data: The scene data to modify.
            mass: The new mass.
                - Shape (): Single mass value applied to all batches
                - Shape: ``(*data.shape,)``: Per-batch mass values

        Note:
            If the mass is non-positive or the link is mocap type, or the link is fixed to world,
            the override will be ignored.

        Raises:
            ValueError: If the data belongs to a different model.

### set_principal_inertia_override

```python
def set_principal_inertia_override(self, data: SceneData, principal_moments: Optional[numpy.typing.NDArray[numpy.float32] | Sequence[numpy.float32]] = None, principal_axes: Optional[numpy.typing.NDArray[numpy.float32] | Sequence[numpy.float32]] = None) -> None
```

Override the principal moments and/or the principal axes of this link about the center of
        mass in the link local frame.

        The stored parameters satisfy ``I = R @ diag(principal_moments) @ R.T`` with ``R`` the
        rotation of ``principal_axes``; the six-component tensor read by
        `get_inertia_override` is synthesized from them and is read-only at runtime.

        Args:
            data: The scene data to modify.
            principal_moments: The three actual, non-mass-normalized
                principal moments ``[I1, I2, I3]`` in mass times length squared, in the order
                that matches the columns of the principal axes rotation. Stored in the given
                order.
                - Shape (3,): Single moments applied to all batches
                - Shape: ``(*data.shape, 3)``: Per-batch moments
                - Omitted or None: every instance keeps its current principal moments
            principal_axes: The ``[x, y, z, w]`` quaternion rotating
                principal-frame vectors into the link local frame. Normalized internally and
                stored with its sign.
                - Shape (4,): Single orientation applied to all batches
                - Shape: ``(*data.shape, 4)``: Per-batch orientations
                - Omitted or None: every instance keeps its current principal axes

        Note:
            Each argument is broadcast independently, so mixed broadcast / per-batch inputs are
            allowed. With one argument omitted only the other is written, and the omitted
            parameter keeps the instance's current effective value (not the model default). With
            both given they are applied atomically per instance: a valid input requires finite,
            strictly positive principal moments satisfying the rigid-body triangle inequalities,
            and a finite, normalizable quaternion; when either is invalid for an instance,
            neither is applied to that instance. Mass and center of mass are never changed.

        Raises:
            ValueError: If the data belongs to a different model, both arguments are omitted,
                or a shape does not match the data.
