# Cub3D

A small first-person raycasting engine written in C with MiniLibX.
It parses a text map, validates the layout, casts rays through the grid and
projects textured wall slices into a game window. This is a 42 Network
coursework snapshot.

## Build and explore

The MiniLibX source and Makefile target macOS graphics frameworks.
Use a Mac with Xcode Command Line Tools and a desktop session. Rebuild
the bundled MiniLibX archive for the current CPU architecture:

```sh
make -C mlx -B all
LIBRARY_PATH="$PWD/mlx" make FLAGS='-Wall -Wextra'
./cub3D maps/map.cub
```

Use the movement and rotation keys to explore the map. The separate
`bonus` target produces `cub3D_bonus`. Use the same library path and
compiler options when building it.

The parser in [`src/parcing`](src/parcing) reads the map and textures.
Rendering and input live in [`src`](src), and the optional variant is
in [`bonus`](bonus). The key challenge is keeping grid collision and
texture selection consistent with the direction of each projected ray.
