# Photometric Stereo — Surface Reconstruction from Lighting Variations

Recovers per-pixel surface normals and albedo maps from a set of images taken under different, known lighting directions. Integrates the normal field into a full 3D surface using the Frankot-Chellappa algorithm.

---

## Overview

Given `n` images of a Lambertian surface under `n` different point light sources, photometric stereo solves a per-pixel linear system to estimate:
- **Surface normal** `n̂(x, y)` — the orientation of the surface at each pixel
- **Albedo** `ρ(x, y)` — the diffuse reflectance coefficient at each pixel

The recovered normals are then integrated into a depth map, producing a full 3D surface reconstruction.

---

## Approach

### 1. Surface Normal Estimation

Under the Lambertian model, pixel intensity is:
```
I = ρ (l · n̂)
```
Stacking `n` images gives an overdetermined system `I = L b` where `b = ρ n̂`. Solved per-pixel via least squares.

### 2. Albedo Recovery

Albedo is the magnitude of the solved vector `b`:
```
ρ = ‖b‖
```

### 3. Surface Integration — Frankot-Chellappa

Converts the gradient field `(p, q)` derived from surface normals into a consistent depth map via frequency-domain integration:
```
Z = IFFT[ (uP + vQ) / (u² + v²) ]
```
This enforces integrability and avoids gradient accumulation errors from direct integration.

---

## Results

### Sphere Rendering — Verifying the Lighting Model

Synthetic sphere rendered under three different light source directions to validate the Lambertian shading model:

| Light 1 | Light 2 | Light 3 |
|---------|---------|---------|
| ![](results/q1b_1.png) | ![](results/q1b_2.png) | ![](results/q1b_3.png) |

### Estimated Albedo and Normal Map (Synthetic)

| Albedo Map | Normal Map |
|-----------|-----------|
| ![](results/q1e_albedo.png) | ![](results/q1e_normal.png) |

### Real Object Reconstruction

| Albedo Map | Normal Map |
|-----------|-----------|
| ![](results/q2b_albedo.png) | ![](results/q2b_normal.png) |

### 3D Surface — Multiple View Angles

| View 1 | View 2 | View 3 |
|--------|--------|--------|
| ![](results/q2e_1.png) | ![](results/q2e_2.png) | ![](results/q2e_3.png) |

### Regularization Parameter Study

Effect of varying the integration regularization terms (λ, μ, ν) on the reconstructed surface:

| λ variation | μ variation | ν variation |
|------------|------------|------------|
| ![](results/q2f_lambda1.png) | ![](results/q2f_mu1.png) | ![](results/q2f_nu1.png) |

---

## File Structure

```
src/
├── q1.py          # Sphere rendering and synthetic normal estimation
├── q2.py          # Real-object photometric stereo and surface integration
└── utils.py       # integrateFrankot() and helper functions
data/
├── input_1.tif    # Object image under lighting direction 1
├── ...
├── input_7.tif    # Object image under lighting direction 7
└── sources.npy    # Light source direction vectors (7×3)
results/           # Output normal maps, albedo maps, surface reconstructions
```

---

## How to Run

```bash
pip install numpy scipy matplotlib

cd src
python q1.py   # Sphere rendering + synthetic stereo
python q2.py   # Real object reconstruction
```

---

## Dependencies

- Python 3.7+
- NumPy
- SciPy
- Matplotlib
