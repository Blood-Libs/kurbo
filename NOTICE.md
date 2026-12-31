# NOTICE

`kurbo` (`Blood-Libs/kurbo`) is an independent, clean-room pure Blood
implementation of 2D computational curves, Bézier geometry, and SVG path parsing.

## Upstream Reference & Algorithms Studied

- **Rust Reference Crate:** `linebender/kurbo` (`kurbo` `0.13.2`, crates.io)
  - **Repository:** <https://github.com/linebender/kurbo>
  - **Crate Version Studied:** `kurbo 0.13.2` (VCS commit `da6747a941c96494e5a4a16962024045da4b5982`)
  - **Original Authors / Copyright:** Copyright (c) 2018–2026 The Kurbo Authors (Raph Levien and contributors, Linebender)
  - **Original License:** Dual-licensed under Apache-2.0 OR MIT (`Apache-2.0 OR MIT`)
- **Mathematical References:**
  - Jim Blinn, *"How to Solve a Cubic Equation"*, and Christoph Peters' Moments in Graphics cubic solver
  - Alberto Giacobello Orellana & Cristiano De Michele, *"Algorithm 1010: Boosting Efficiency in Solving Quartic Equations with No Compromise in Accuracy"*, ACM TOMS 46(2), 2020
  - I. F. D. Oliveira & R. H. C. Takahashi, *"An Enhancement of the Bisection Method Average Performance Preserving Minmax Optimality"* (ITP Method), ACM TOMS 47(1), 2020
  - Raph Levien, *"Flattening Quadratic Béziers"* (parabolic approximation flattening)
  - W3C SVG 1.1 / SVG 2.0 Path Data Grammar & Appendix F.6.5/F.6.6 Elliptical Arc Implementation Notes
  - Google FontTools `cu2qu` cubic-to-quadratic B-spline conversion

## Semantics Implemented

- **2D Primitives (`primitives.blood`):** `Axis`, `Point`, `Vec2`, `Size`, `Insets`, `Affine` (2×3 augmented matrix, `translate`, `scale`, `rotate`, `skew`, `reflect`, `inverse`, `determinant`, SVD singular values & post-scale rotation, matrix norms, `transform_rect_bbox`), and `TranslateScale`.
- **2D Shapes (`shapes.blood`):** `Rect`, `RoundedRectRadii`, `RoundedRect`, `Circle`, `CircleSegment`, `Ellipse` (Kummer series + AGM perimeter, tight affine bbox, exact area/winding), `Triangle`, `Line`, and `ConstPoint`.
- **Polynomial Solvers & Quadrature (`common.blood`):** Zero-allocation `solve_quadratic`, `solve_cubic`, `solve_quartic`, `solve_quintic_between` (Rolle + ITP + safeguarded Newton polishing), `solve_itp`, and Gauss-Legendre 8/9/16/24-point quadrature tables.
- **Parametric Curves (`curves.blood`):** `QuadBez`, `QuadSpline`, `CubicBez` (de Casteljau `subdivide`, `subsegment`, `raise`, `to_quads`, `approx_spline` / `cubics_to_quadratic_splines`, exact `extrema` & `bounding_box`, `inflections`, `tangents_to_point`, adaptive 8/16/24-point Gauss-Legendre `arclen`, ITP `inv_arclen`, Green's theorem `signed_area`, analytical/quintic `nearest`, `intersect_line`, zero-allocation parabolic `flatten`), plus elliptical `Arc` & `SvgArc` (`from_svg_arc`, `to_cubic_beziers`).
- **Paths & SVG (`bezpath.blood`, `svg.blood`):** `BezPath`, `PathEl`, `PathSeg`, zero-allocation `area`/`perimeter`/`winding`/`contains`/`bounding_box`/`control_box`/`apply_affine`/`flatten`, `flatten_into`, `reverse_subpaths`, `close_all_subpaths`, and full SVG 1.1/2.0 `d="..."` parser (`from_svg`, `from_svg_bytes`) and serializer (`to_svg`, `to_svg_into`).

This repository contains no source code copied verbatim from any upstream crate;
all Blood source files are original implementations written in Blood `v0.0.26` and
licensed under the MIT License (see `LICENSE`).
