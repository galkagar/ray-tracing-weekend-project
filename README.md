# Ray Tracer (C++)

A path tracer written in C++20, built by following Peter Shirley's
[*Ray Tracing in One Weekend*](https://raytracing.github.io/books/RayTracingInOneWeekend.html)
chapter by chapter, then extended beyond the book with **multithreaded rendering**.

![Rendered scene](images/render.png)

*Default scene: a diffuse sphere, a hollow glass sphere and a fuzzy metal sphere,
with depth of field. 400×225, 10 samples per pixel.*

## Features

- **Materials:** Lambertian (diffuse), metal with adjustable fuzz, and dielectric (glass) with
  refraction, total internal reflection and Schlick's approximation for reflectance.
- **Camera:** positionable camera (`lookfrom` / `lookat` / `vup`), adjustable field of view,
  and defocus blur (depth of field) by sampling rays from a lens disk.
- **Anti-aliasing:** multiple random samples per pixel.
- **Recursive ray bouncing** with a maximum depth, and a small hit offset to avoid shadow acne.
- **Multithreading (beyond the book):** the image is split into horizontal bands, one per hardware
  thread (`std::thread`). Each thread writes its rows into a shared framebuffer, which is
  written out as a PPM image once all threads finish.

## Project structure

| File | Contents |
| --- | --- |
| `vec3.h`, `ray.h` | vector maths and the ray type |
| `hitable.h`, `sphere.h` | hit records, the `hitable` interface, spheres and the scene list |
| `material.h` | Lambertian, metal and dielectric materials |
| `camera.h` | camera setup, per-pixel sampling and the threaded render loop |
| `framebuffer.h` | the shared image buffer and PPM output |
| `main.cpp` | scene definition |

## Build and run

Requires CMake 4.0+ and a C++20 compiler.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
./build/ray_tracying > image.ppm
```

The image is written to stdout in PPM format; progress goes to stderr.
On macOS, convert it to PNG with `sips -s format png image.ppm --out image.png`.
