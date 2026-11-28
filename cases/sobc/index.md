---
layout: default
title: SOBC Final Mesh
description: Final-time SOBC mesh inspection with greedy boundary-layer extrusion, crinkle sections, layer coverage, and mesh-quality diagnostics.
---

<div class="case-nav"><a href="{{ '/' | relative_url }}">Home</a> / <a href="{{ '/geometry/' | relative_url }}">Geometry meshes</a> / SOBC</div>

# SOBC — final mesh and boundary layers

<div class="scope-banner">MESH INSPECTION · FINAL MESH TIME 5 · NO CFD RESULTS</div>

This case examines the final SOBC mesh produced with EASYMESH's surface mesh extrusion stage. The boundary layers use greedy, quality-constrained front advancement while keeping the physical hull fixed. Only the final mesh snapshot is visualized here; the numeric mesh-time directory is a meshing output, not a physical simulation time.

<div class="metric-row"><div class="metric"><div class="metric-label">Final cells</div><div class="metric-value">1,464,724</div></div><div class="metric"><div class="metric-label">Inserted layer cells</div><div class="metric-value">90,271</div></div><div class="metric"><div class="metric-label">Committed layers</div><div class="metric-value">5</div></div><div class="metric"><div class="metric-label">Layer 5 wall-area coverage</div><div class="metric-value">94.81%</div></div></div>

<div class="download-box"><strong>Test the final mesh:</strong> <a class="button button-primary" href="{{ '/downloads/sobc-time5-mesh.zip' | relative_url }}">Download SOBC time-5 mesh (44.5 MiB)</a><div class="small-note">Final mesh topology only, with a viewer marker and minimal inspection controlDict. No STL, earlier meshes, full meshing configuration, or CFD solution fields.</div></div>

## Hull surface tessellation

<div class="figure-block"><img src="{{ '/cases/sobc/images/sobc_hull_mesh.png' | relative_url }}" alt="SOBC final hull surface mesh with original polygon edges"><div class="figure-caption">The original, unmirrored half-domain hull patch: 20,044 faces and 20,396 patch vertices. Mesh connectivity is retained; the hull is not smoothed or reconstructed for presentation.</div></div>

## Crinkle-style mesh sections

The views below follow the presentation used for the KCS and propeller cases: whole cells intersected by a reference plane are retained, with original cell faces and edges. These are crinkle views, not interpolated planar cuts. Colour indicates equivalent cell length, <code>V<sup>1/3</sup></code>, in metres, with a common scale for the domain, longitudinal and transverse views. The close-up uses a separately labelled local scale.

<div class="figure-block"><img src="{{ '/cases/sobc/images/sobc_domain_section.png' | relative_url }}" alt="SOBC whole-domain longitudinal crinkle view coloured by equivalent cell length"><div class="figure-caption">Domain-scale section near the symmetry plane, y = 0.002 m. The view shows the background grid and refinement toward the hull.</div></div>

<div class="figure-block"><img src="{{ '/cases/sobc/images/sobc_longitudinal.png' | relative_url }}" alt="SOBC longitudinal crinkle mesh view around the full hull"><div class="figure-caption">Closer longitudinal view at the same reference plane. The retained cells show refinement transitions along the hull without introducing new cut-cell faces.</div></div>

<div class="figure-block"><img src="{{ '/cases/sobc/images/sobc_transverse.png' | relative_url }}" alt="SOBC transverse crinkle mesh view at x equals 1.45 metres"><div class="figure-caption">Transverse section at x = 1.45 m, showing the hull-adjacent grid and its connection to the surrounding mesh.</div></div><div class="figure-block"><img src="{{ '/cases/sobc/images/sobc_layer_detail.png' | relative_url }}" alt="Close view of SOBC original boundary-layer cells"><div class="figure-caption">Near-wall detail at the same transverse location, using a local 0.00216 to 0.025 m colour scale to resolve the smaller cells. Original cells are shown at higher magnification; no gaps are filled or topology altered for appearance.</div></div>

## Boundary-layer schedule and coverage

The effective geometric schedule starts at **1.5 mm**, requests **5 layers**, and uses a **1.1 growth ratio**. The requested cumulative front path is **9.15765 mm**. These values come from the active first-height, layer-count and growth-ratio settings, and agree with the run diagnostics. Older legacy thickness/count entries in the configuration do not define this run's schedule.

| Layer | Requested increment (mm) | Requested cumulative path (mm) | Original wall-area coverage | Inserted cells |
|---|---:|---:|---:|---:|
| 1 | 1.50000 | 1.50000 | 98.80% | 18,893 |
| 2 | 1.65000 | 3.15000 | 98.63% | 18,766 |
| 3 | 1.81500 | 4.96500 | 98.23% | 18,543 |
| 4 | 1.99650 | 6.96150 | 96.27% | 17,316 |
| 5 | 2.19615 | 9.15765 | 94.81% | 16,753 |

<div class="figure-block"><img src="{{ '/cases/sobc/images/sobc_layers.png' | relative_url }}" alt="SOBC per-layer coverage, requested heights and inserted-cell counts"><div class="figure-caption">Five committed extrusion passes. Coverage is measured against the original wall area; the cell counts sum to 90,271.</div></div>

The run reports **SUCCESS_PARTIAL**. Local quality constraints stop or shorten some columns rather than forcing the requested advance everywhere. The five committed layers therefore do not imply that every wall location reaches the complete nominal thickness.

Wall-area coverage and vertex advance measure different things:

- **94.81%** is the original wall area associated with a valid swept cell in the fifth layer. It is not the fraction that reaches the complete requested thickness.
- **90.39%** of original wall vertices have a nonzero recorded front path.
- **68.05%** of original wall vertices reach the full requested 9.15765 mm path, within a relative tolerance of 10⁻⁸.

<div class="figure-block"><img src="{{ '/cases/sobc/images/sobc_hull_paths.png' | relative_url }}" alt="SOBC cumulative front-advance diagnostic mapped to the fixed hull"><div class="figure-caption">Cumulative front advance from the matching extrusion diagnostics, mapped onto the original physical-wall vertices. This is a front-path diagnostic, not movement of the hull or a CFD field. The physical wall remains fixed.</div></div>

## Final mesh quality

The author-supplied <code>checkMesh -latestTime</code> output, using version 2512, reports **Mesh OK** for mesh time 5. Cell, point and boundary-patch counts were cross-checked against the final topology loaded for these figures.

| Reported quantity | Result |
|---|---:|
| Points | 1,536,515 |
| Faces / internal faces | 4,465,168 / 4,391,917 |
| Boundary faces / patches | 73,251 / 7 |
| Connected regions | 1 |
| Maximum / average non-orthogonality | 69.999341° / 5.3098555° |
| Maximum skewness | 3.3500284 |
| Maximum aspect ratio | 50.558965 |
| Minimum / maximum cell volume | 1.0049216 × 10⁻⁸ / 0.008 m³ |
| Total volume | 719.78987 m³ |
| Maximum cell openness | 4.369413 × 10⁻¹⁶ |

The topology, face-pyramid and positive-volume checks passed. The reported maximum non-orthogonality is close to the configured 70° ceiling, and the minimum volume is approximately 0.49% above the configured 10⁻⁸ m³ floor. This is a passing mesh check with limited margin to those two settings, not evidence of unconstrained mesh quality.

### Geometry-based distributions

<div class="figure-block"><img src="{{ '/cases/sobc/images/sobc_distributions.png' | relative_url }}" alt="SOBC equivalent cell-size, internal-face alignment and centroid-line offset distributions"><div class="figure-caption">As in the existing geometry-inspection posts: cell-size distribution, internal-face non-orthogonality and centroid-line skewness proxy. These are independent Python geometry diagnostics, separate from the checkMesh pass/fail report.</div></div>

| Independent internal-face diagnostic | Median | p95 | p99 |
|---|---:|---:|---:|
| Non-orthogonality | 0.00° | 3.86° | 25.24° |
| Centroid-line skewness proxy | 4.4e-15 | 0.0341 | 0.1583 |

The geometry calculation uses the original double-precision point coordinates, area-weighted polygon-face centres and signed face-pyramid cell geometry. Equivalent cell length is <code>V<sup>1/3</sup></code>. The centroid-line proxy is the perpendicular distance from a face centre to the owner–neighbour centreline, divided by the separation of those cell centres; it is not the checker's skewness metric. Its plot shows the lower 99.5% of values, as in the existing posts, while the table reports the stated full-distribution percentiles.

### Cell composition

| Cell type, as reported by checkMesh | Count |
|---|---:|
| Hexahedra | 1,427,377 |
| Prisms | 2,401 |
| Wedges | 2,328 |
| Tet wedges | 2,327 |
| Polyhedra | 30,291 |
| Tetrahedra / pyramids | 0 / 0 |

### Boundary patches

| Patch | Faces |
|---|---:|
| `Box0.XMIN` | 3,575 |
| `Box0.XMAX` | 3,575 |
| `Box0.YMIN` | 30,617 |
| `Box0.YMAX` | 11,440 |
| `Box0.ZMIN` | 2,000 |
| `Box0.ZMAX` | 2,000 |
| `hull` | 20,044 |

## Final-mesh camera orbit

<div class="figure-block"><img src="{{ '/cases/sobc/images/sobc_time5_orbit.gif' | relative_url }}" alt="Camera orbit of the static SOBC time-5 hull mesh" loading="lazy"><div class="figure-caption">A camera orbit around the final, unmirrored hull mesh. This is not a simulation, a layer-growth animation or a comparison between meshing stages.</div></div>

## Inspect or test the snapshot

The download follows the other geometry bundles: the final time-5 topology is stored as a standalone static mesh under <code>constant/polyMesh</code>. Extract the ZIP, open <code>mesh.foam</code> in ParaView and select the static inspection time **0**. This packaging clock does not add an earlier meshing state. With a compatible checker installed, run the following from the extracted <code>sobc-time5</code> folder:

```bash
checkMesh -latestTime
```

The five mesh topology files are unchanged copies of the final output; their hashes are included in the archive. The small inspection <code>controlDict</code> is supplied for convenience and is not the original meshing or simulation configuration.

[ZIP checksum]({{ '/downloads/sobc-time5-mesh.zip.sha256' | relative_url }}) · [Download aggregate analysis data]({{ '/cases/sobc/data/summary.json' | relative_url }}) · [Download per-layer coverage data]({{ '/cases/sobc/data/layer_coverage.csv' | relative_url }})

## Scope

This post is limited to final-mesh topology, geometry and extrusion diagnostics. It does not report a CFD solution, wall y⁺, forces, resistance, convergence or agreement with experiments. The supplied check is not presented as a global self-intersection audit. The reported extrusion-stage runtime was **526.18 s**; this excludes the earlier meshing stages and is not a hardware-normalized performance benchmark.
