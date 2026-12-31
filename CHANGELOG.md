# Changelog

## v0.1.0 (2026-12-31)

Initial pure Blood `v0.0.26` port of `kurbo 0.13.2`:

- **2D Primitives:** `Axis`, `Point`, `Vec2`, `Size`, `Insets`, `Affine` (including SVD singular values, post-scale rotation, reflection, matrix norms, and `transform_rect_bbox`), and `TranslateScale`.
- **2D Shapes:** `Rect`, `RoundedRectRadii`, `RoundedRect`, `Circle`, `CircleSegment`, `Ellipse` (Kummer series + AGM perimeter), `Triangle`, `Line`, and `ConstPoint`.
- **Polynomial Solvers & Quadrature:** Zero-allocation `solve_quadratic`, `solve_cubic`, `solve_quartic` (Orellana & De Michele Algorithm 1010 with biquadratic rounding guard), `solve_quintic_between` (Rolle + ITP + safeguarded Newton polishing), `solve_itp`, and Gauss-Legendre 8/9/16/24-point quadrature tables.
- **Bézier & Arc Curves:** `QuadBez`, `QuadSpline`, `CubicBez` (`eval`, `deriv`, `subsegment`, `subdivide`, `raise`, `to_quads`, cu2qu `approx_spline`, `extrema`, `bounding_box`, `inflections`, `tangents_to_point`, adaptive Gauss-Legendre `arclen`, ITP `inv_arclen`, Green's theorem `signed_area`, analytical/quintic `nearest`, `intersect_line`, parabolic `flatten`), `Arc`, `ArcAppendIter`, and `SvgArc` (`from_svg_arc`, `to_cubic_beziers`).
- **Paths & SVG:** `BezPath`, `PathEl`, `PathSeg`, `area`, `perimeter`, `winding`, `contains`, `bounding_box`, `control_box`, `apply_affine`, `flatten`, `flatten_into`, `reverse_subpaths`, `close_all_subpaths`, and full SVG 1.1/2.0 `d="..."` parser (`from_svg`, `from_svg_bytes`) and serializer (`to_svg`, `to_svg_into`).
- **Verification:** 37 tests (ported upstream unit/regression tests, `@budget(max_heap_allocs: 0)` proofs, and `std.Tape` property/fuzz tests), `0` lint findings, `caps: []`, `0 unsafe`.
