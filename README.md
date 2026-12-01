# carp-csg

Zero-allocation, Lipschitz-safe 3D Signed Distance Field (SDF) & material-carrying Constructive Solid Geometry (`MatSDF`) combinator kit for Carp:

- **Exact & Lipschitz-corrected 3D primitives**: `sd-sphere`, `sd-ellipsoid`, `sd-box`, `sd-chamfer-box`, `sd-frustum-box-y`, `sd-cyl-x/y/z`, `sd-capped-cone-y`, `sd-torus-x/y/z`, `sd-capsule`, `sd-tapered-capsule`, `sd-octahedron`, `sd-ngon-prism-y`, `sd-arch-x/z`, `sd-helix-ramp-y`, `sd-cupped-cap-y`, and flanged pipe/U-trap builders.
- **Domain operators**: `rot90-x/z`, `rot45-x/z`, `rot-xz-x/z`, `dom-octant-x/z`, `polar-r/t`, `dom-rep-clamped`, `dom-twist-x/z`, `dom-sway`, `op-corbel-y`.
- **Boolean, chamfer & smooth combinators**: `op-union`, `op-sub`, `op-isect`, `op-shell`, `op-chamfer-union/sub`, `op-smooth-union/sub`, plus stack-value `MatSDF` combinators (`m-union`, `m-smooth-union`, `m-sub`, `m-smooth-sub`).

## Usage

```clojure
(load "../carp-csg/csg.carp")
```
