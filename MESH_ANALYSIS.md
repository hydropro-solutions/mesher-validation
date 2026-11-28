---
layout: default
title: Mesh Analysis Methodology
description: Geometry-only OpenFOAM mesh inspection methodology and visualization notes. 
---

# Geometry-only mesh analysis methodology

The KCS, sphere, and propeller cases are treated strictly as **geometry and mesh data**. No CFD solution fields, convergence histories, forces, or solver-result claims are used on these pages.

## Visualizations

The surface figures show the supplied object boundary tessellation. The mesh-section figures are **crinkle-style views**: cells intersecting the reference plane are retained with their original cell faces instead of creating a smooth planar cutter. This makes local refinement and topology transitions visible without inventing a new triangulated slice.

The supplied KCS case is a half-domain mesh about `y = 0`. For the KCS **surface and object-patch figures only**, the hull patch is mirrored about `y = 0` so visitors can inspect the complete hull shape. Cell, face, point, and patch counts remain those of the original supplied half-domain mesh.

## Reported quantities

The pages report mesh topology counts, boundary-patch face counts, object bounds and surface area, cell-volume/equivalent-length distributions, internal-face non-orthogonality, and a centroid-line skewness proxy.

Equivalent cell length is `V^(1/3)`. The non-orthogonality and skewness values are independent geometry diagnostics computed from the mesh connectivity and geometry; they are not presented as OpenFOAM `checkMesh` pass/fail results.

## Downloadable dataset

The repository includes a geometry-only ZIP containing only the OpenFOAM mesh topology needed for inspection: `points`, `faces`, `owner`, `neighbour`, and `boundary`, plus an empty `foam.foam` marker for each case. It contains no CFD run results.


## SOBC final-mesh inspection

SOBC analyzes only mesh time 5. The page keeps the existing surface/crinkle and
three-distribution presentation. Polygon-face and signed-pyramid geometry is
computed in Python from double-precision source points. The minimum and total
volumes and maximum non-orthogonality agree with the supplied mesh check.
The checker's average angle is reproduced as acos(mean(cos(theta))); it is not
the arithmetic mean of the individual angles. The percentile table uses the
individual internal-face angles.

The centroid-line skewness proxy is the shortest distance from a face centre
to the owner-neighbour centreline divided by centre separation. Its displayed
histogram retains the lower 99.5% of samples; percentiles use all samples.
It is not substituted for the native checker's skewness statistic.

Layer coverage is based on original wall area and is separate from vertex-path
coverage or the fraction reaching the full requested path. The front-path map
is not physical-wall motion. The orbit is a static final-mesh camera view.
Only the five final mesh topology files are distributed, with a minimal viewer
marker and inspection controlDict. No STL, prior mesh times, original configs,
CFD results or diagnostic point paths are included in the SOBC download.
