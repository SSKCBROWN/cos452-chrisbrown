
# Arcane Energy Core

For my capstone project, I created an interactive 3D scene of an arcane energy core using WebGL2. The scene is inspired by a personal game design concept of mine called Arcane Automation and features a floating crystal suspended above a pedestal. My goal was to combine techniques learned throughout the semester into a focused and visually polished scene rather than develop a complete game.

**Author:** Christopher Brown

[Live Demo](https://sskcbrown.github.io/cos452-chrisbrown/capstone/)

## Project Overview

The scene consists of a rotating purple crystal, a layered pedestal with a generated stone texture, and a luminous segmented energy ring. The user can orbit the scene, adjust the camera distance, and pause or resume the animation.

## Controls

| Input | Action |
|---|---|
| Mouse drag | Orbit camera |
| Arrow keys | Rotate camera |
| Scroll wheel | Zoom in and out |
| + / - | Adjust camera distance |
| Spacebar | Pause or resume animation |

## Development Process

### Phase 1 — Project Foundation
Adapted the Week 12 starter solution into a standalone capstone project, retaining the WebGL2 initialization, shader compilation, matrix helpers, and animation loop.

### Phase 2 — Geometry and Depth Testing
Constructed a custom octahedral crystal from eight triangular faces and reused cube geometry to create the pedestal. Depth testing ensures that closer surfaces correctly obscure farther surfaces.

### Phase 3 — Camera and Transformations
Implemented an independent orbit camera with keyboard and mouse controls, perspective projection, zoom, and vertical rotation limits. Separate model matrices allow objects to move independently of the camera.

### Phase 4 — Lighting and Textures
Adapted Blinn-Phong specular lighting from Week 11 and texture mapping from Week 9. Generated a 32-by-32 pixel stone texture in JavaScript and applied UV coordinates to the pedestal.

### Phase 5 — Animation
Used delta time to maintain frame-rate-independent rotation and a sine function to create smooth levitation. The pause control freezes animation without disabling camera interaction.

### Phase 6 — Visual Refinement
Added a second pedestal layer, a procedurally generated energy ring, and secondary directional lighting. Additive blending and depth masking create a luminous effect while preserving correct object occlusion.

## Course Techniques Used

- Vertex and fragment shaders
- Interleaved vertex buffers
- Custom 3D geometry and face normals
- Model, view, and projection matrices
- Depth testing
- Ambient, diffuse, and Blinn-Phong specular lighting
- UV mapping and texture sampling
- Frame-rate-independent animation
- Keyboard and pointer interaction
- Additive blending and depth masking
- Canvas resizing and device pixel ratio handling

The project builds upon course starter code and previous weekly assignments, particularly Weeks 7–13. The crystal, energy ring, and stone texture are generated within the project without external models or textures.

## Future Improvements

With additional development time, I would improve the material appearance, add more detailed magical energy effects, and explore integrating the energy core into a larger interactive environment inspired by Arcane Automation.

## Running Locally

Open the project using a local HTTP server, such as VS Code Live Server, in a WebGL2-compatible browser.
