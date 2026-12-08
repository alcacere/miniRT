*This project has been created as part of the 42 curriculum by alcacere.*

<div align="center">

# miniRT

**A multithreaded path tracer in C: global illumination, glass, metal and BVH acceleration.**

![42 Madrid](https://img.shields.io/badge/42-Madrid-000000?style=flat-square&logo=42&logoColor=white)
![Language](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![Graphics](https://img.shields.io/badge/MiniLibX-X11-orange?style=flat-square)
![Threads](https://img.shields.io/badge/pthreads-32%20threads-informational?style=flat-square)
![Norminette](https://img.shields.io/badge/norminette-passing-2ea44f?style=flat-square)

<!-- Add a render here: ![Cornell box](docs/cornell_box.png) -->

</div>

---

## Description

miniRT renders 3D scenes described in a `.rt` text file. The subject asks for a basic ray tracer. This one goes further and is a **Monte Carlo path tracer**: rays bounce around the scene, so soft shadows, colour bleeding between walls and refraction come out of the physics rather than special cases. The included `scene.rt` is a version of the classic **Cornell box**.

### Features

- **Shapes:** sphere, plane, cylinder and cone (with caps), plus triangle as a bonus.
- **Materials:** diffuse (Lambertian), **metal** (reflective, slight fuzz) and **glass** (dielectric, index 1.5, with Fresnel/Schlick reflection).
- **Textures:** procedural **checkerboard** and **bump map**, which perturbs surface normals.
- **Emissive lights:** each light `L` becomes a glowing sphere that lights the scene through bounced rays.
- **BVH:** a bounding volume hierarchy of axis-aligned bounding boxes, so each ray tests far fewer objects.
- **Multithreading:** the image is split into horizontal bands rendered by 32 `pthread`s.
- **Anti-aliasing:** stratified sampling with a 30×30 grid (900 samples per pixel) and up to 10 bounces.
- **Numerically stable:** intersections use a stable quadratic formula (Vieta) to avoid catastrophic cancellation, and the random number generator is an xorshift with a guard against a zero seed.

## Instructions

Requirements: Linux with X11 (`libx11-dev`, `libxext-dev`). libft and MiniLibX are git submodules:

```bash
git clone --recurse-submodules https://github.com/alcacere/miniRT.git
cd miniRT
make
./miniRT scene.rt
```

Press `Esc` or close the window to quit.

### Scene file format

Each line is one element. Vectors are `x,y,z`, colours are `R,G,B` in 0–255, and diameters are halved into radii. An optional last token sets the material.

| Id | Element | Parameters |
| :---: | :--- | :--- |
| `A` | Ambient light | ratio · colour |
| `C` | Camera | position · direction (normalised) · FOV |
| `L` | Light | position · brightness · colour |
| `sp` | Sphere | centre · diameter · colour · [material] |
| `pl` | Plane | point · normal (normalised) · colour · [material] |
| `cy` | Cylinder | centre · axis · diameter · height · colour · [material] |
| `co` | Cone | centre · axis · diameter · height · colour · [material] |
| `tr` | Triangle | point A · point B · point C · colour · [material] |

Materials: `metal`, `glass`, `checker`, `bumpmap`.

```text
A  0.05                 255,255,255
C  0,5,-15  0,0,1       45
L  0,9,5    0.8         255,255,255
pl 0,0,0    0,1,0       220,220,220   checker
pl -5,0,0   1,0,0       255,20,20
cy -2,3.5,6.5  0,1,0  3  7   220,220,220
sp 2,1.5,3.5   3      255,255,255   glass
```

## Project structure

```text
miniRT/
├── Makefile  scene.rt
├── include/            # structures, camera, hittable, objects, parse, texture…
└── src/
    ├── core/           # main, camera, threaded render, scatter (materials), textures
    ├── math/           # vec3, rays, AABB, physics, xorshift RNG, atof
    ├── objects/        # sphere, plane, cylinder, cone, triangle, BVH, world
    └── parser/         # .rt parsing and validation
```

## Resources

- [Ray Tracing in One Weekend series — Peter Shirley](https://raytracing.github.io/)
- [Physically Based Rendering (PBR book)](https://pbr-book.org/)
- [Cornell box — Wikipedia](https://en.wikipedia.org/wiki/Cornell_box)
- [MiniLibX documentation — harm-smits](https://harm-smits.github.io/42docs/libs/minilibx)

**Credits:** parts of the render engine and lighting were adapted and refactored from a peer's implementation (dlesieur) before being extended with BVH, materials, textures, cones and triangles.

**Use of AI:** this README was drafted with AI assistance from the repository's code and reviewed by the author.
