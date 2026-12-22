# How much clearance is left when two pins share a fixed spacing?

Partial research contribution to [SolidCraft #1626](https://github.com/tangency-labs/solidcraft/issues/1626) · 22 December 2026 · @alphadl

**Two individually acceptable holes can leave almost no margin for a pair of pins.** In a SolidCraft plate with 40.08 mm between hole centers, a 4.90 mm pin centered in either hole has 0.04229 mm of radial clearance. Fix the two pins on the drawing axes, 40.00 mm apart, and each has just **0.00242 mm** left. Correct the spacing in the design and the gap returns to 0.04229 mm. Both STL export settings give the same result at this precision. [1, 2]

This note covers export geometry and dimensional checks before slicing. The figures are calculations on four saved meshes. Physical fit, printer accuracy and slicer behavior on these files were outside the test (unverified). The author maintains the project that supplied the public test data. AI assistance was used for the calculations, source checks and drafting. The new research text is available under **MIT OR Apache-2.0**. The source files retain their existing licenses.

## What changed between the four exports?

The 60 × 40 × 6 mm plate has two straight through-holes. Each profile is a regular 40-sided polygon inscribed in a circle of radius 2.50 mm. The polygons are in the sketch itself. The default and compact exports triangulate the same profiles differently. This makes it possible to vary the triangle count while keeping the hole shape fixed. [1, 2]

The drawing locates the centers at (−20, 0) mm and (+20, 0) mm. It allows 0.05 mm of center error per hole and requires the spacing to lie between 39.95 and 40.05 mm. Moving each center outward by 0.04 mm satisfies the first rule and exceeds the spacing limit by 0.03 mm. The **pin test is a separate calculation** added here. The archived drawing does not specify pins. [1]

| STL in the archive [1] | Triangles | Distinct Z coordinates | Measured spacing (mm) | Spacing check | Width across flats (mm) | Gap per fixed pin (mm) |
| --- | ---: | ---: | ---: | --- | ---: | ---: |
| `offset.stl` | 2,956 | 9 | 40.08000 | Fail | 4.98459 | 0.00242 |
| `compact/offset.stl` | 340 | 2 | 40.08000 | Fail | 4.98459 | 0.00242 |
| `nominal.stl` | 2,870 | 9 | 40.00000 | Pass | 4.98459 | 0.04229 |
| `compact/nominal.stl` | 340 | 2 | 40.00000 | Pass | 4.98459 | 0.04229 |

These four files come from one design family and one exporter version. The two holes give equal results within the displayed precision. Extra digits help compare numerical methods and convey no physical measurement accuracy. [1]

## Where the clearance went

For a regular polygon with radius *R* and *n* sides, bisecting one side gives a right triangle with angle π/*n* radians at the center. The perpendicular distance to the side is *R* cos(π/*n*). In this plate, the vertex circle measures 5.00000 mm across, while the flats are separated by 5 cos(π/40) mm, or 4.9845867 mm. The difference costs 0.0077067 mm on each side. A pin of radius 2.45 mm centered on the opening therefore has 0.0422933 mm of clearance. [1, 2, 3]

The offset plate has a vertex facing along the X axis. The closest side normal lies π/40 radians from that axis. Moving the pin by 0.04 mm toward that vertex reduces the perpendicular clearance by 0.04 cos(π/40) mm. The ideal gap is then (2.50 − 0.04) cos(π/40) − 2.45 mm, or 0.0024166 mm. Direct measurement of the exported segments gives 0.0024159 mm. The gap is still positive. A failed spacing requirement alone does not prove interference. [1]

**A useful counterexample.** Suppose the assembly also needs at least 0.030 mm of radial clearance per pin. This is an illustrative requirement. For the same symmetric layout and polygon orientation, the largest outward spacing error it permits is 2 × (2.50 − 2.48 / cos(π/40)) mm, about 0.02466 mm. A plate at 40.04 mm would pass the drawing's spacing check yet miss this extra requirement. This last case is an analytic prediction for ideal polygons, separate from the four measured files. [1, 2]

## How to reproduce the measurements

Download the [fixed archive][archive]. Its SHA-256 digest is `6d3ec79bc0b1a9393ae32a16619a18d9f15844722cedb95171299bab02c9f61a`. The root and `compact/` directories each contain a `trace.json` with the STL digests. Both traces identify SolidCraft 0.68.0 and the checker version 0.6.0. The calculation here reads the STL vertices independently, without running the archived scripts. [1, 4]

1. **Read the meshes.** Skip the 80-byte binary STL header, read the little-endian 32-bit triangle count, then read the three vertex triples from each 50-byte record. Interpret coordinates in millimeters as specified by the example. Merge only exactly equal coordinate triples. Preserve vertex order within each triangle. [1, 4]
2. **Check the surface.** Reject repeated faces and zero-area triangles. Count each directed edge and its reverse. Each occurs exactly once. The vertex graph is connected, and the edges opposite each vertex in its incident triangles form one cycle. The Euler characteristic, vertices minus edges plus faces, is −2 for all four meshes. The archived reports also record a passing floating-point self-intersection test. That test was not independently repeated. [1]
3. **Recover the two profiles.** Among triangles spanning different heights, take those wholly inside the band |X| < 27 mm and |Y| < 5 mm. Split them by the sign of X. For these files each selected triangle projects onto a single edge in the XY plane. Each hole has the same 40 XY points at every height. Verify that consecutive points in angular order match those projected edges. Average the 40 distinct points for each center and measure the distance between centers. This shortcut depends on the regular, uniformly sampled profiles. [1, 2]
4. **Measure a fixed pin.** For each counterclockwise edge from A to B, take the signed perpendicular distance from the pin center P to the line through that edge. It equals the two-dimensional cross product of B − A and P − A divided by the length of B − A. Take the smallest value over all edges and subtract 2.45 mm. For these convex profiles, every side bounds the opening, so this directly tests the disk against every side. Repeat at the measured hole center and the drawing center. For width, project all vertices onto each edge normal and take the smallest projection span. [1]
5. **Cross-check the volume.** Sum the signed tetrahedral volumes det(A, B, C) / 6 for all oriented triangle vertices A, B and C relative to the origin. The analytic plate volume is the rectangular volume less two polygonal prisms. Each prism has a cross-sectional area of 40 × (2.50 mm)² × sin(2π/40) / 2 and height 6 mm. The expected volume is 14,165.348302 mm³. Both offset exports give 14,165.348330 mm³ and both nominal exports give 14,165.348289 mm³. Moving the holes preserves the ideal volume, which explains why a volume check misses the spacing error. [1, 2]

## What this tells someone preparing a print

A closed mesh, a correct overall size and a very close volume match all coexist with the failed spacing check here. The offset plate calls for a change to the sketch parameter. No mesh repair was applied. Changing the triangulation of these flat walls alone left the measured problem intact. A genuinely circular CAD hole approximated by the exporter would be a different experiment. [1, 2]

Prusa documents that its slicer can repair some model defects automatically. For an investigation after a failed print, it helps to retain the original STL, the units used at import, any repair or scaling steps, and the actual file or toolpath used for printing. A measurement on the original STL describes that stage only. [5] A separate SolidCraft user report illustrates why a defect count can also be hard to act on without locations. The file in that report was unavailable for this study. [6]

A physical follow-up could print repeated specimens in two orientations, record the machine, material, slicer profile and compensation settings, then measure hole positions and clearance with a documented measurement uncertainty. A two-pin gauge would test the assembly constraint directly. This follows the broader principle of evaluating a manufacturing process with measured test artifacts. No physical specimens were produced here. [7]

## Terms used here

- **Pitch** is the distance between the two hole centers. The drawing calls this spacing. [1]
- **Tessellation** is a representation of a surface by adjoining facets. These STL files use triangles. [1, 4]
- **Width across flats** is the distance between opposite parallel sides of a regular even-sided polygon. Here it is smaller than the diameter through opposite vertices. [1, 3]
- **Radial clearance** is the smallest gap from a round pin to the surrounding wall at a stated axis position. Zero denotes contact in this idealized geometry. [1]
- **Closed surface** here means a triangle surface with no exposed boundary edges. Checking how triangles meet at vertices and whether surfaces cross requires additional tests. [1, 3]

## Sources

1. [Frozen plate archive][archive], commit `0963f21651f2a7aa343eca941740aa54b5758280`, retrieved 22 December 2026. Inputs are `plate.json`, the four STLs, both traces and the companion JSON reports. Tables, volume comparisons and pin calculations above are original analyses of those inputs.
2. [SolidCraft sketch and extrusion recipe](https://github.com/alphadl/mesh-repair-mcp/blob/60ddaa45615b5b974c04d172ae008ebcdf4b29e8/examples/solidcraft/build.json) and [export settings](https://github.com/alphadl/mesh-repair-mcp/tree/60ddaa45615b5b974c04d172ae008ebcdf4b29e8/examples/solidcraft#compare-two-tessellations), 22 December 2026.
3. [SolidCraft research request #1626](https://github.com/tangency-labs/solidcraft/issues/1626), 16 October 2026, sections on mesh export accuracy and printable mesh validity.
4. Library of Congress, [STL file format, binary](https://international.loc.gov/preservation/digital/formats/fdd/fdd000505.shtml), FDD000505, description updated February 2025.
5. Prusa Knowledge Base, [Corrupted 3D models for printing](https://help.prusa3d.com/article/corrupted-3d-models-for-printing_2205), section on repair using PrusaSlicer, accessed 22 December 2026. Public documentation only.
6. [SolidCraft issue #29487](https://github.com/tangency-labs/solidcraft/issues/29487), observed behavior and requested edge locations, accessed 22 December 2026.
7. S. Moylan et al., [An Additive Manufacturing Test Artifact](https://www.nist.gov/publications/additive-manufacturing-test-artifact), *Journal of Research of NIST*, 119 (2014), abstract, DOI 10.6028/jres.119.017.

[archive]: https://github.com/alphadl/mesh-repair-mcp/raw/0963f21651f2a7aa343eca941740aa54b5758280/solidcraft/plate-replay.zip
