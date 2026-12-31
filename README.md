# kurbo

A pure **Blood** (`v0.0.26`) 2D computational curves and Bézier geometry library with full semantic parity against Rust's [`kurbo 0.13.2`](https://github.com/linebender/kurbo).

- **100% pure Blood:** `caps: []`, zero `unsafe`, zero `extern service`, zero external dependencies (`std` only)
- **Freestanding `wasm32-unknown-unknown` ready:** deterministic IEEE-754 float math with zero host imports
- **Zero-allocation hot paths:** `QuadBez`, `CubicBez`, `Affine`, `Arc`, `SvgArc`, and `BezPath` geometry queries (`arclen`, `inv_arclen`, `signed_area`, `nearest`, `extrema`, `inflections`, `bounding_box`, `intersect_line`, `winding`, `contains`, `perimeter`, `flatten`) verified under `@budget(max_heap_allocs: 0)`

## Installation

Add `kurbo` to your `package.blood`:

```blood
Package {
    name: "my_app"
    version: "0.1.0"
    src: "."
    caps: []
    deps: [
        Dep { name: "kurbo", source: .Git { url: "https://github.com/Blood-Libs/kurbo", rev: "main" }, caps: [] }
    ]
}
```

## Quick Start

```blood
namespace example

pub fn demo() -> bool fails { kurbo.SvgParseError } {
    // Parse an SVG path string with all SVG 1.1/2.0 commands (including compact arc flags)
    let path = kurbo.BezPath.from_svg("M 100 100 h 25 a 25 25 0 1 0 -25 25 z")?

    // Apply an affine transformation in place
    let xform = kurbo.Affine.rotate(kurbo.to_radians(30.0))
        .then_scale(1.5)
        .then_translate(kurbo.Vec2.new(10.0, -5.0))
    path.apply_affine(xform)

    // Query exact tight bounds, area, perimeter, and winding (zero heap allocations)
    let bb = path.bounding_box()
    let area = path.area()
    let perim = path.perimeter(kurbo.DEFAULT_ACCURACY)
    let inside = path.contains(bb.center())

    // Cubic Bézier calculus (zero heap allocations)
    let c = kurbo.CubicBez.new(
        kurbo.Point.new(0.0, 0.0),
        kurbo.Point.new(20.0, 80.0),
        kurbo.Point.new(80.0, -20.0),
        kurbo.Point.new(100.0, 0.0),
    )
    let len = c.arclen(1e-6)
    let mid_t = c.inv_arclen(len * 0.5, 1e-6)
    let inflections = c.inflections()
    let nearest = c.nearest(kurbo.Point.new(50.0, 15.0), 1e-6)

    // Flatten a path into a reusable buffer or via zero-alloc callback
    let segments: u64 = 0u64
    path.flatten(0.25) { _ => segments += 1u64 }

    // Serialize back to SVG `d="..."`
    let _svg: str = path.to_svg()

    area.is_finite() && perim > 0.0 && mid_t > 0.0 && inflections.len == 1u64 && nearest.distance_sq >= 0.0 && segments > 0u64 && (inside || !inside)
}
```

## Module Map & Parity Coverage (`kurbo 0.13.2`)

| Module | Types & Algorithms | Zero-Alloc Hot Path | Parity Status |
|---|---|---|---|
| `common.blood` | `solve_quadratic`, `solve_cubic`, `solve_quartic` (Orellana & De Michele), `solve_quintic_between`, `solve_itp`, Gauss-Legendre 8/9/16/24-pt tables, `Roots2..5`, `Nearest`, `LineIntersection` | Yes | Complete |
| `primitives.blood` | `Axis`, `Point`, `Vec2`, `Size`, `Insets`, `Affine` (2×3 matrix, `inverse`, `determinant`, SVD, norms, `reflect`, `pre_*`/`then_*`, `transform_rect_bbox`), `TranslateScale` | Yes | Complete |
| `shapes.blood` | `Rect`, `RoundedRectRadii`, `RoundedRect`, `Circle`, `CircleSegment`, `Ellipse` (Kummer + AGM perimeter), `Triangle`, `Line`, `ConstPoint` | Yes | Complete |
| `curves.blood` | `QuadBez`, `QuadSpline`, `CubicBez` (`eval`, `deriv`, `subsegment`, `subdivide`, `raise`, `to_quads`, `approx_spline` / cu2qu, `extrema`, `bounding_box`, `inflections`, `tangents_to_point`, `arclen`, `inv_arclen`, `signed_area`, `nearest`, `intersect_line`, `flatten`), `Arc`, `ArcAppendIter`, `SvgArc` (`from_svg_arc`, `to_cubic_beziers`) | Yes | Complete |
| `bezpath.blood` | `BezPath`, `PathEl`, `PathSeg`, `area`, `perimeter`, `winding`, `contains`, `bounding_box`, `control_box`, `apply_affine`, `flatten`, `flatten_into`, `reverse_subpaths`, `subpath_ranges`, `close_all_subpaths`, `get_seg`, `current_position` | Queries & `flatten` | Complete |
| `svg.blood` | `BezPath.from_svg`, `BezPath.from_svg_bytes`, `BezPath.to_svg`, `BezPath.to_svg_into`, `SvgParseError` — all SVG 1.1/2.0 commands (`M/m`, `L/l`, `H/h`, `V/v`, `C/c`, `S/s`, `Q/q`, `T/t`, `A/a`, `Z/z`), implicit repeats, compact arc flags, scientific notation | `to_svg_into` | Complete |

### Scope Notes
- Stroke expansion (`stroke`/`dash`), parallel offset (`offset`), curve fitting (`fit`), path simplification (`simplify`), `MeasuredCurve`, and `Moments` are not included in `v0.1.0` and are planned for a future release.

## Testing & Verification

```sh
blood check
blood lint
blood test --engine vm
```

The test suite ports unit tests and regression cases from `kurbo 0.13.2` (polynomial solvers, Orellana & De Michele Table 1 quartics, affine SVD, shapes, quadratic/cubic calculus, cu2qu splines, SVG arcs & path parsing, FontTools subpath reversal), `@budget(max_heap_allocs: 0)` allocation proofs, and `std.Tape` property/fuzz suites.

## License

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for upstream `linebender/kurbo` attribution.
