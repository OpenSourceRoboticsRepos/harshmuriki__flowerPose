# CLAUDE.md

## What this is

FlowerPose: code and data for "Robotic 3D Flower Pose Estimation for Small-Scale Urban Farms"
(Muriki, Teo, Sengupta, Hu; ICRA 2025, arXiv:2509.02870). A FarmBot with a camera end-effector
scans strawberry plants; Polycam reconstructs coloured point clouds; flowers are detected and boxed in 3D;
the flower pose (normal) is estimated by fitting a superellipsoid, a paraboloid and a plane to the petal
points and compared with manually labelled cuboids (AWS SageMaker Ground Truth).

Research code: scripts and notebooks with hard-coded Windows paths, no package, no tests.

## Layout

- `pose estimation/Pose_Estimation_All.py` - main evaluation script (Table I). For each plant:
  loads `FinalDatasets/Data<N>/D<N>.ply`, ground truth `output<N>.json` (cuboids scaled by 25),
  detections `Final Results/Test3 Final/Data<N>_arrays.npz` (dict center/R/extent per box);
  matches detection to ground truth (centre distance < 0.02), HSV-filters petals and pistil
  (DBSCAN), fits the three shapes with `scipy.optimize.least_squares` / PCA, prints angle errors,
  writes a results CSV. `Pose_Estimation.ipynb` is the single-plant interactive version.
- `deeplearning/` - detection stage: projects the cloud onto 6 occupancy-grid images, runs a
  Roboflow-hosted detector (API key in the code) or colour thresholding, lifts 2D boxes to 3D with
  DBSCAN, writes the `*_arrays.npz` files. Needs the hosted Roboflow model.
- `farmbot/` - FarmBot API control, image download, video utilities (needs a FarmBot account/robot).
- `thresholding/` - HSV threshold tools/notebooks.
- `FinalDatasets/Data1..10` - scans (PLY ~80-100 MB each) + labels; `Final Data/` duplicates the PLYs.
  Paper plants 1..7 = Data4..Data10 (see `FinalDatasets/OldData - NewData.txt`); plant 8 = iPhone scan
  (`pose estimation/WhiteStrawberryIPhone.ply`; its bbox JSON does not match `Data11_arrays.npz`).
- `Final Results/Test3 Final` - detections used for the paper (Test1/Test2 older runs).

## Docker (replication)

- `Dockerfile` (python:3.11-slim-bookworm, open3d 0.19, numpy 1.26, scipy 1.15), CPU only.
- `.dockerignore` restricts the build context to the script, the Data4..Data10 scans and Test3 results.
- `docker/pose_estimation_all.patch` - applied at build time to a copy of the upstream script:
  env-var paths (`FLOWERPOSE_ROOT`, `FLOWERPOSE_OUT`, `FLOWERPOSE_PLANTS`), adds the missing
  `import json`, disables the blocking Open3D window (`FLOWERPOSE_PLOT=1` re-enables it), runs
  plants 4..10 (11 has no matching ground truth).
- `docker/run_demo.py` - runs the patched script, parses the angle errors and the CSV, compares to
  Table I, prints `[demo] RESULT: PASS|FAIL`.

```
docker build -t osrr/harshmuriki__flowerpose:demo .
docker run --rm osrr/harshmuriki__flowerpose:demo
```
Runs in ~10 s and reproduces Table I (49/61 = 80.3 % found; mean plane error 7.7 deg).

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/harshmuriki__flowerpose:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/harshmuriki__flowerpose:demo osrr/harshmuriki__flowerpose:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
