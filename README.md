# COS 452 — WebGL2 Graphics Programming

**Christopher Brown — Fall 2026**

A collection of weekly graphics programming labs exploring WebGL2, JavaScript, and GLSL. These exercises progress from basic rendering to interactive 3D graphics, building skills applicable to game development and real-time rendering.

## Weekly labs

Click a lab title to launch its browser-based demo. Source links open the corresponding implementation on GitHub.

### [Week 01 — Canvas & Clear Color](https://sskcbrown.github.io/cos452-chrisbrown/week01/index.html)
Animated RGB background transitions using WebGL2 canvas resizing and clear colors; includes smooth color fades and console logging.

[Source code](https://github.com/SSKCBROWN/cos452-chrisbrown/blob/main/week01/index.html)

### [Week 02 — Drawing Points](https://sskcbrown.github.io/cos452-chrisbrown/week02/index.html)
Introduces vertex and fragment shaders by drawing points with customized positions, size, and color.

[Source code](https://github.com/SSKCBROWN/cos452-chrisbrown/blob/main/week02/index.html)

### [Week 03 — Hello Triangle](https://sskcbrown.github.io/cos452-chrisbrown/week03/index.html)
Renders two triangles using vertex buffers and demonstrates clip-space clipping.

[Source code](https://github.com/SSKCBROWN/cos452-chrisbrown/blob/main/week03/index.html)

### [Week 04 — Attributes & Uniforms](https://sskcbrown.github.io/cos452-chrisbrown/week04/index.html)
Uses per-vertex colors and a brightness uniform to control triangle shading.

[Source code](https://github.com/SSKCBROWN/cos452-chrisbrown/blob/main/week04/index.html)

### [Week 05 — Multiple Triangles & VBOs](https://sskcbrown.github.io/cos452-chrisbrown/week05/index.html)
Renders three triangles with interleaved position and color attributes, including a square formed by two triangles.

[Source code](https://github.com/SSKCBROWN/cos452-chrisbrown/blob/main/week05/index.html)

### [Week 06 — Transformation Matrices](https://sskcbrown.github.io/cos452-chrisbrown/week06/index.html)
Explores translation, rotation, scaling, and the effect of matrix multiplication order.

[Source code](https://github.com/SSKCBROWN/cos452-chrisbrown/blob/main/week06/index.html)

### [Week 07 — Camera Basics (MVP)](https://sskcbrown.github.io/cos452-chrisbrown/week07/week7_index.html)
Implements aspect-aware orthographic projection, keyboard camera panning and zoom, and two independently positioned squares.

[Source code](https://github.com/SSKCBROWN/cos452-chrisbrown/blob/main/week07/week7_index.html)

### [Week 08 — Cube & Depth Testing](https://sskcbrown.github.io/cos452-chrisbrown/week08/index.html)
Renders a rotating 3D cube with six distinct face colors, depth testing, and perspective projection.

[Source code](https://github.com/SSKCBROWN/cos452-chrisbrown/blob/main/week08/index.html)

### [Week 09 — Textures](https://sskcbrown.github.io/cos452-chrisbrown/week09/index.html)
Maps a custom image onto a quad and explores UV coordinates, vertical flipping, texture wrapping, and filtering.

[Source code](https://github.com/SSKCBROWN/cos452-chrisbrown/blob/main/week09/index.html)

### [Week 10 — Lighting Basics](https://sskcbrown.github.io/cos452-chrisbrown/week10/index.html)
Uses face normals, directional diffuse lighting, ambient lighting, and transformed normals on a rotating cube.

[Source code](https://github.com/SSKCBROWN/cos452-chrisbrown/blob/main/week10/index.html)

### [Week 11 — Advanced Lighting](https://sskcbrown.github.io/cos452-chrisbrown/week11/index.html)
Explores Blinn-Phong specular highlights, point lighting, distance attenuation, and adjustable shininess in code.

[Source code](https://github.com/SSKCBROWN/cos452-chrisbrown/blob/main/week11/index.html)

### [Week 12 — Animation & Interaction](https://sskcbrown.github.io/cos452-chrisbrown/week12/index.html)
Implements delta-time animation, held-arrow-key rotation, pointer dragging, and a spacebar auto-spin toggle.

[Source code](https://github.com/SSKCBROWN/cos452-chrisbrown/blob/main/week12/index.html)

### [Week 13 — Blending & Transparency](https://sskcbrown.github.io/cos452-chrisbrown/week13/index.html)
Explores alpha blending, quad draw order, additive blending, and depth masking on a rotating transparent 3D cube.

[Source code](https://github.com/SSKCBROWN/cos452-chrisbrown/blob/main/week13/index.html)


## Capstone Project

### [Arcane Energy Core](https://sskcbrown.github.io/cos452-chrisbrown/capstone/)

An interactive WebGL2 scene inspired by Arcane Automation, featuring a levitating crystal, a textured layered pedestal, an animated energy ring, and an independent orbit camera.

Combines 3D geometry, transformations, depth testing, lighting, texturing, animation, interaction, and additive blending.

[Project Documentation](capstone/README.md) | [Source Code](capstone/index.html)

## Technologies and skills

- HTML5 Canvas, JavaScript, WebGL2, and GLSL ES 3.00
- Vertex buffers, shader attributes, uniforms, and texture sampling
- Transformation matrices, camera controls, perspective projection, and depth testing
- Diffuse and specular lighting, frame-rate-independent animation, and interactive input
- Alpha and additive blending, transparency, draw order, and depth masking

## Running locally

Clone the repository and serve its root directory using a local HTTP server (such as VS Code Live Server). Open the desired weekly HTML file in a WebGL2-compatible browser.

This repository contains coursework and is updated as additional labs are completed.
