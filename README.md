# 🌹 Taif Rose · وردة الطائف

A 3D rose drawn entirely in glowing **points and lines** with raw **WebGL**. No libraries, no frameworks, just one HTML file.

**▶ Live demo:** https://shahadeissaalharbi.github.io/taif-rose/

## What it does
- The petals bloom open layer by layer, starting with the outer ones.
- It rotates slowly on its own. Drag to turn it, click to make it bloom again.
- About 40k points and lines are drawn on the GPU with additive blending, so they glow.
- Each petal is shaded by a light direction computed from its surface normals.

## How it works
| Part | Idea |
|---|---|
| Petals | Each one is a parametric surface. A spine curve curls outward as the rose opens, the sides cup inward (`v²`), and a small sine wave ruffles the edges. |
| Bloom | An easing function moves each petal from closed (`b = 0`) to open (`b = 1`), with a delay for each layer. |
| Lighting | Normals come from the cross product of neighbouring grid points, then `dot(normal, light)`. |
| Rendering | A vertex shader handles rotation and perspective. A fragment shader draws soft round points. Blending is `ONE, ONE` (additive). |

## Run it
Open `index.html` in any modern browser.

## Tech
HTML · JavaScript · WebGL (GLSL shaders) · Math: vectors, parametric surfaces

---
Made by **Shahad Alharbi**
