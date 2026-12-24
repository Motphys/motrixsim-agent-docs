# motrixsim.render.Tensor

Module: [`motrixsim.render`](../modules/motrixsim.render.md)

This struct records metadata for a GPU buffer. By convention, it is referred to as a `tensor`.
    Direct data manipulation on this tensor is not currently supported. Instead, this type serves
    as an intermediate representation and is intended to be packaged into a DLPack tensor,
    which can then be consumed by other downstream frameworks.

## Properties

| Name | Type | Description |
|------|------|-------------|
| `device` | `str` |  |
| `dtype` | `str` |  |
| `shape` | `list[int]` |  |

### device

```python
device: str
```

### dtype

```python
dtype: str
```

### shape

```python
shape: list[int]
```

## Methods

| Name | Signature | Description |
|------|-----------|-------------|
| `dim` | `(self) -> int` |  |
| `element_size` | `(self) -> int` |  |
| `numel` | `(self) -> int` |  |
| `stride` | `(self) -> list[int]` |  |
| `to_dlpack` | `(self) -> Any` | Exports the tensor as a DLPack PyCapsule with a Channels-Last physical layout. |

### dim

```python
def dim(self) -> int
```

### element_size

```python
def element_size(self) -> int
```

### numel

```python
def numel(self) -> int
```

### stride

```python
def stride(self) -> list[int]
```

### to_dlpack

```python
def to_dlpack(self) -> Any
```

Exports the tensor as a DLPack PyCapsule with a Channels-Last physical layout.
        This method allows zero-copy data sharing between this Rust tensor and
        Python frameworks. It provides an NCHW logical view over a buffer that
        is physically stored in NHWC format (Channels-Last).
        Returns:
            PyCapsule: A Python object named "dltensor" compatible with DLPack.
        Memory & Shape (Channels-Last):
            - Logical View: NCHW (Batch, Channels, Height, Width).
            - Physical Layout: NHWC (The memory is physically stored as Channels-Last).
            - Data Type: f32 (32-bit Float).
        Safety & Lifecycle:
            - Initial State: Ownership resides with the PyCapsule. If deleted before consumption,
              the memory is safely reclaimed by the capsule's destructor.
            - Post-Consumption: Once consumed (e.g., `torch.from_dlpack(cap)`), ownership transfers
              to the framework. Deleting the capsule afterward will NOT affect the exported tensor.
