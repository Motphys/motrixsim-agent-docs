# transmission [MPEX]

**Path**: `transmission`
**Tag**: `transmission`
**Parent**: `mujoco`
**Children**: `transmission/surface`
**Rust Type**: `model::transmission::Transmission`

Native Motrix transmissions between drive coordinates and contact surfaces.

## transmission/surface [MPEX]

**Path**: `transmission/surface`
**Tag**: `surface`
**Parent**: `transmission`
**Children**: none
**Rust Type**: `model::transmission::SurfaceTransmission`

Mapping from a scalar joint velocity to additional geom-local surface motion.

### Attributes

| Name | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `name` | `string` | no | — | [MPEX] Optional diagnostic name. |
| `geom` | `string` | yes | `""""` | [MPEX] Target geometry name. |
| `joint` | `string` | yes | `""""` | [MPEX] Scalar dynamical joint name. |
| `motion` | `string` | yes | — | [MPEX] Translation or rotation of the contact surface. Choice: `translation`, `rotation`. |
| `axis` | `real(3)` | yes | `""` | [MPEX] Nonzero geom-local axis, normalized during compilation. |
| `origin` | `real(3)` | no | — | [MPEX] Geom-local rotation origin; forbidden for translation. |
| `ratio` | `real` | no | `1.0` | [MPEX] Signed transmission ratio, with units determined by motion and joint type. |

