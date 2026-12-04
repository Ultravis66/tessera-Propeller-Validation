# Marine propeller with Tessera: mesh, flow and comparison

A four-bladed marine propeller in open water, meshed with [Tessera](https://github.com/Ultravis66/tessera) and solved with OpenFOAM 14. This is the Tessera re-run of the case in [marine-propeller-simulation](https://github.com/Ultravis66/marine-propeller-simulation), where the same propeller was computed with OpenFOAM on a snappyHexMesh mesh and with STAR-CCM+.

![The propeller coloured by pressure with the wake behind it](images/view3d_wake.png)

*The propeller coloured by pressure, and the velocity along the shaft on the plane through the axis: the water is drawn in and leaves as a faster jet.*

## The case

Everything is taken from the original case, so the two can be compared directly.

| | |
| --- | --- |
| Geometry | the propeller of the [original repository](https://github.com/Ultravis66/marine-propeller-simulation) (`Propeller.stl` there; Tessera carries its surface as `tests/validation/data/propeller_surface.npz`): diameter 0.72 m, four blades, on a shaft |
| Water | density 1000 kg/m³ |
| Inflow | 2 m/s along the shaft |
| Speed of rotation | 400 rpm (41.89 rad/s), advance ratio 0.42 |
| Domain | a box 7 m long and 2.4 m square, slip sides |
| Rotation | a rotating frame (MRF) in a cylinder round the propeller, x from −0.1 to 0.95 m, radius 0.5 m: the zone of the original case |
| Model | steady, k-omega SST with wall functions, inlet k 0.015 and omega 3 as in the original |
| Compared | thrust and torque on the propeller |

## What it is compared with

There are no measurements for this propeller: it comes from a public CAD library and is not a catalogued design. The reference is the pair of earlier computations in the original repository:

| Earlier computation | Thrust | Torque |
| --- | ---: | ---: |
| OpenFOAM, snappyHexMesh mesh with 8 layers, rotating frame | 4506 N | about 735 N m |
| STAR-CCM+, trimmed mesh with 14 prism layers, 8.3 million cells, turning mesh | 4520 N | about 735 N m |

So this page shows how closely Tessera's meshes reproduce two other computations. It is a comparison between codes and meshes, not a validation against a measured value. As an independent estimate, the Wageningen B-series for a similar propeller (B4-70, pitch ratio 1.05 to 1.12) gives 4000 to 4500 N and 480 to 560 N m at this advance ratio, good to about ±10 %.

## Results

Acceptance was set at ±5 % on both thrust and torque. No Tessera run met both, so the case is recorded as a miss.

| Tessera mesh | Cells | Thrust | Torque | Forces |
| --- | ---: | ---: | ---: | --- |
| Snapped, 5 layers, propeller cells 3.1 mm ([record](results/medium_zone_disk.json)) | 2,600,968 | 3795 N (−15.8 %) | 728.6 N m (−0.9 %) | flat from iteration 800 |
| Snapped, 5 layers, propeller cells 6.25 mm ([record](results/coarse_zone_disk.json)) | 586,343 | 3711 N (−17.7 %) | 756.5 N m (+2.9 %) | settled |
| Offset layers, 4 layers of 0.6 mm, cells 6.25 mm ([record](results/coarse_disk_offset4.json)) | 578,321 | 4757 N (+5.6 %) | 841 N m (+14.4 %) | settled |
| Cut cells, no layers, cells 6.25 mm ([record](results/coarse_disk_cut.json)) | 671,042 | 5214 N (+15.7 %) | 860.6 N m (+17.1 %) | not settled after 4000 iterations |

The pictures on this page are from the first row, the finest mesh.

### The study of 21 November 2026

Fourteen runs on an earlier build of the mesher, varying the wall treatment and the rotating zone on the coarse sizes (propeller cells 6.25 mm) unless stated. Each has its record. "Stopped at 4000 iterations" means the residual target was not reached by the iteration limit; `thrust_swing` in each record is how much the thrust still moved at the end.

| Run (record) | Cells | Thrust | Torque | End of run |
| --- | ---: | ---: | ---: | --- |
| [coarse_disk_1layer](results/study_20261121/coarse_disk_1layer.json): coarse, original zone, snapped mesh with 1 layer | 422,311 | 4272 N (-5.2 %) | 748 N m (+1.8 %) | stopped at 4000 iterations |
| [coarse_disk_2layers](results/study_20261121/coarse_disk_2layers.json): coarse, original zone, snapped mesh with 2 layers | 463,079 | 4028 N (-10.6 %) | 751 N m (+2.2 %) | stopped at 4000 iterations |
| [coarse_disk_2layers_symm](results/study_20261121/coarse_disk_2layers_symm.json): coarse, original zone, 2 layers, the four sides as symmetry instead of a slip wall | 463,079 | 4027 N (-10.6 %) | 751 N m (+2.2 %) | stopped at 4000 iterations |
| [coarse_disk_nolayers](results/study_20261121/coarse_disk_nolayers.json): coarse, original zone, snapped mesh without layers | 381,703 | 4004 N (-11.1 %) | 712 N m (-3.2 %) | settled |
| [coarse_zone_disk](results/study_20261121/coarse_zone_disk.json): coarse, rotating zone as in the original case on disk: x -0.1 to 0.95 m (ends on the hub), radius 0.5 m | 586,343 | 3749 N (-16.8 %) | 777 N m (+5.7 %) | settled |
| [coarse](results/study_20261121/coarse.json): snapped mesh, propeller cells 6.25 mm, box 25 mm, 5 default layers | 586,343 | 3382 N (-24.9 %) | 586 N m (-20.3 %) | settled |
| [medium](results/study_20261121/medium.json): snapped mesh, propeller cells 3.1 mm, box 12.5 mm, 5 default layers (close to the snappyHexMesh sizes) | 2,600,968 | 3534 N (-21.6 %) | 592 N m (-19.5 %) | stopped at 1829 iterations |
| [coarse_disk_cut](results/study_20261121/coarse_disk_cut.json): coarse, original zone, cut cells, no layers | 430,981 | 4777 N (+6.0 %) | 806 N m (+9.7 %) | stopped at 4000 iterations |
| [coarse_disk_offset4](results/study_20261121/coarse_disk_offset4.json): coarse, original zone, offset layers: 4 layers, first cell 0.6 mm (y+ about 100), ratio 1.3 | 587,754 | 4696 N (+4.2 %) | 897 N m (+22.1 %) | stopped at 4000 iterations |
| [coarse_disk_offset8](results/study_20261121/coarse_disk_offset8.json): coarse, original zone, offset layers: 8 layers, first cell 0.2 mm (y+ about 35), ratio 1.3 | 752,444 | 4622 N (+2.6 %) | 947 N m (+28.9 %) | stopped at 4000 iterations |
| [coarse_disk_offset4_edges](results/study_20261121/coarse_disk_offset4_edges.json): coarse sizes with automatic refinement to 1.6 mm at blade edges and tips (minCellSize), offset layers: 4 layers, first cell 0.6 mm | 1,541,509 | 4904 N (+8.8 %) | 835 N m (+13.6 %) | stopped at 4000 iterations |
| [coarse_zone_readme](results/study_20261121/coarse_zone_readme.json): coarse, rotating zone as in the published topoSetDict: a cylinder along z, radius 0.64 m, centred at x 0.56 | 586,343 | 3988 N (-11.5 %) | 869 N m (+18.2 %) | stopped at 4000 iterations |
| [coarse_zone_big](results/study_20261121/coarse_zone_big.json): coarse, rotating zone enlarged: x -0.5 to 1.8 m, radius 0.8 m | 586,343 | 5320 N (+18.1 %) | 836 N m (+13.8 %) | stopped at 4000 iterations |
| [coarse_zone_huge](results/study_20261121/coarse_zone_huge.json): coarse, rotating zone x -1 to 3.5 m, radius 1 m: does the thrust settle as the zone grows? | 586,343 | 375 N (-91.7 %) | 218 N m (-70.3 %) | stopped at 3794 iterations |

Two more results are quoted in the Tessera guide without a record kept: the propeller on a turning (sliding) mesh, 436,000 cells, 6.7 turns: 3887 N (−13.7 %) and 583 N m (−20.7 %); and a snapped mesh with 2 layers at 2.1 million cells: −6.1 % and +7.6 % (its archived run stopped with an error at iteration 2264).

## What the comparison shows

* **The torque agrees, the thrust does not.** On the finest mesh the torque is within 1 % and the thrust is 16 % low. The snapped meshes all give less thrust than the reference; the cut-cell and offset-layer meshes on the coarse sizes give more.
* **The rotating zone decides more than the mesh.** On one coarse mesh, moving the ends of the zone changed the thrust from 3382 N to 5320 N. Four times the cells changed it by 4 %. The original zone ends at x = 0.95 m and the blade roots reach x = 0.977 m, so about 5 % of the blade area lies outside the rotating zone, in the reference computation too.
* **The wall treatment matters.** The blades are 7 to 15 mm thick. With 6.25 mm cells a blade is one to two cells thick and its edges are not resolved, and each meshing method shapes them differently. With snapped cells, thrust rose from −17 % to −5 % as the layers were reduced from five to one, while y+ rose from about 100 to about 900, far outside the range wall functions are meant for.
* **The reference is not a measurement.** Both earlier computations share the same kind of set-up; the snappyHexMesh mesh kept its layers only in places. The run with the turning mesh, which does not depend on a rotating zone, gave lower thrust and torque than either.

What would settle it: measured open-water data for this propeller, or turning-mesh runs on finer meshes.

## The flow

![Velocity along the shaft](images/flow.png)

*Velocity along the shaft on the plane through the axis. The dashed line is the rotating zone.*

| | |
| --- | --- |
| ![Pressure on the blades from upstream](images/view3d_pressure_front.png) | ![Pressure on the blades from downstream](images/view3d_pressure_back.png) |
| *Suction sides: low pressure, lowest behind the leading edges.* | *Pressure sides.* |

![Vortices at the blades](images/view3d_vortices.png)

*Surfaces of constant Q (10 000 1/s²), coloured by speed: the vortices at the blade tips and edges. They do not continue downstream as spirals, because a steady rotating-frame computation turns the flow only inside the zone.*

## The mesh

![Mesh on the plane through the axis](images/mesh.png)

*The mesh on the plane through the axis: 100 mm cells far away, 25 mm in the wake box, 12.5 mm round the propeller, 3.1 mm on its surface.*

![Mesh round a blade section](images/mesh_blade.png)

*A blade section at 70 % of the radius (plane y = 0.25 m): snapped cells and five wall layers. Mesh check: maximum skewness 2.99, maximum non-orthogonality 69.9 degrees, no failed checks; meshed in 99 seconds.*

## Run it again

The settings of the finest run are in [case/](case) (mesh, solver and rotating-zone dictionaries). From a built Tessera checkout:

```bash
python3 -B tools/validation/runner.py propeller medium_zone_disk --root "$HOME/tessera-benchmark-runs" --jobs 1
```

The [case definition](https://github.com/Ultravis66/tessera/blob/main/tests/validation/cases/propeller.py) holds every variant and the study notes. The finest run took 99 seconds to mesh and 4.6 hours to solve on 16 cores.

## Related

* [marine-propeller-simulation](https://github.com/Ultravis66/marine-propeller-simulation): the original case, geometry and the reference numbers.
* [Tessera](https://github.com/Ultravis66/tessera): the mesher.
* [tessera-validation](https://github.com/Ultravis66/tessera-validation): the benchmarks with measured or exact references.
* [NASA Rotor 37 with Tessera](https://github.com/Ultravis66/NASA-Rotor37-turbomachinery-tessera): the compressor rotor against NASA data.

## Licence

GPL-3.0-or-later, as Tessera: see [LICENSE](LICENSE). The propeller geometry and the reference numbers belong to the original repository.
