# ATAK 3D Tiles export (`/save_grid_atak_tiles`)

```
ros2 service call /save_grid_atak_tiles std_srvs/srv/Trigger '{}'
ros2 service call /export_status std_srvs/srv/Trigger '{}'
```

The service queues a map snapshot on either TSDF backend and returns the job ID and output path.
When `export_status` reports `complete`, the job directory under `output_directory` contains
`atak_tiles/tileset.json`, `atak_tiles/tiles/*.glb`, and a `run.json` with checksums. Resolve both services
under the mapper's namespace if it runs in one.

Content is untextured. Each spatial cell has a chain of levels of detail using `refine: REPLACE`,
so the client refines as the camera approaches. Larger meshes are split into spatial cells.

The service requires a geographic anchor from a configured map or manual datum, or from a NavSatFix
and heading. With georeferencing set to `off` or no valid anchor, it rejects the request.

## Parameters

| Parameter | Default | Meaning |
|---|---|---|
| `atak_tiles_altitude_mode` | `ground` | `ground`: lowest vertex at ellipsoid height 0 (same as the zip export). `ellipsoid`: height = geo-anchor altitude + odom z. |
| `atak_tiles_lod_multipliers` | `4,2,1` | Voxel multipliers, coarse to fine. A level with multiplier m keeps about 1/m^2 of the triangles. 1 to 8 values in [1, 64]. |
| `atak_tiles_max_tris` | `200000` | Target triangle count of the finest level per spatial cell (min 1000). |
| `atak_tiles_error_scale` | `1.0` | Multiplies every LOD geometric error (`grid res x multiplier`; the finest level is 0). Raise it to make the client switch to finer tiles later, lower it to switch earlier. |

## Serving to ATAK

Serve the completed job's `atak_tiles` directory from a static web server and add
`http://<host>:8080/tileset.json` as an online map source in ATAK.
