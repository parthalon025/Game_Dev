# Game Development Research: Shaders, VFX, and Visual Effects

**Date:** 2026-03-21
**Series:** Game Development Deep Research (#20)
**Scope:** Shader programming fundamentals, essential game shader effects, particle systems, post-processing, screen effects / "juice", 2D lighting, optimization
**Confidence:** High (well-documented domain with extensive open-source examples and tutorials)

---

## Table of Contents

1. [Shader Fundamentals](#shader-fundamentals)
2. [Essential Game Shaders](#essential-game-shaders)
3. [2D Lighting](#2d-lighting)
4. [Particle Systems](#particle-systems)
5. [Post-Processing](#post-processing)
6. [Screen Effects / "Juice"](#screen-effects--juice)
7. [Learning Resources](#learning-resources)
8. [Optimization](#optimization)
9. [Sources](#sources)

---

## Shader Fundamentals

### What Is a Shader?

A shader is a small program that runs on the GPU rather than the CPU. Shaders execute in parallel across thousands of GPU cores, processing vertices, pixels, or arbitrary compute workloads simultaneously. Every visible pixel in a modern game passes through at least two shader stages before reaching the screen.

The term "shader" originally referred to programs that computed shading (light and shadow), but modern shaders handle everything from geometry deformation to physics simulation to post-processing effects.

### Shader Types

#### Vertex Shader (Mandatory)

The vertex shader runs once per vertex in a mesh. Its primary job is transforming vertex positions from model space into clip space (the coordinate system the GPU uses to determine what's on screen). It can also pass data downstream to the fragment shader.

**Inputs:** Vertex attributes (position, normal, UV coordinates, vertex color, tangent)
**Outputs:** Transformed position (`gl_Position` in GLSL, `SV_POSITION` in HLSL), plus any varyings/interpolants for the fragment shader

**Common uses beyond position transformation:**
- Vertex displacement (waves, wind, breathing animations)
- Skeletal animation (bone transforms applied per-vertex)
- Billboarding (rotating quads to face the camera)
- Passing computed values (lighting direction, fog factor) to fragment stage

#### Fragment / Pixel Shader (Mandatory)

The fragment shader runs once per fragment (candidate pixel) after rasterization. It determines the final color of each pixel. This is where most visual effects happen.

**Inputs:** Interpolated varyings from the vertex shader (UVs, normals, world position), uniforms (textures, time, parameters)
**Outputs:** A color value (RGBA), and optionally a depth value

**Common operations:**
- Texture sampling and blending
- Lighting calculations (diffuse, specular, ambient)
- Normal mapping
- Alpha testing / transparency
- Color manipulation (tinting, grading, effects)

#### Geometry Shader (Optional)

Runs after the vertex shader and can generate new primitives (points, lines, triangles) from existing ones. It receives a complete primitive as input and can output zero or more primitives.

**Use cases:**
- Wireframe rendering
- Grass/fur generation (extruding quads from surface triangles)
- Point sprite expansion
- Shadow volume extrusion
- Silhouette edge detection for outlines

**Performance note:** Geometry shaders are often slower than expected because they break GPU parallelism assumptions. Modern pipelines prefer mesh shaders (DirectX 12 / Vulkan) or compute-shader-based approaches for the same tasks.

#### Compute Shader (Independent)

Compute shaders exist outside the traditional graphics pipeline. They execute arbitrary parallel computations on the GPU without being tied to vertices or pixels.

**Use cases:**
- GPU particle simulation
- Physics calculations
- Image processing (blur, convolution)
- Terrain generation
- Culling and indirect draw setup
- AI/pathfinding on GPU

**Key difference:** Compute shaders use thread groups and shared memory, making them ideal for general-purpose GPU (GPGPU) work. They read/write to buffers and textures directly.

#### Tessellation Shaders (Optional, Two Stages)

- **Hull/Control Shader:** Determines how much to subdivide a patch
- **Domain/Evaluation Shader:** Computes the position of each new vertex

Used for adaptive level-of-detail on terrain, water surfaces, and displacement mapping. Less common in indie/2D games.

### The GPU Rendering Pipeline

The fixed-function and programmable stages execute in this order:

```
1. Application Stage (CPU)
   - Game logic, scene graph, draw calls
   - Sends vertex data + draw commands to GPU

2. Vertex Shader (Programmable) ★
   - Per-vertex transformations
   - Model → World → View → Clip space

3. Tessellation (Optional, Programmable)
   - Hull shader → Fixed-function tessellator → Domain shader
   - Subdivides geometry for detail

4. Geometry Shader (Optional, Programmable)
   - Can create/destroy primitives
   - Runs per-primitive

5. Clipping (Fixed-Function)
   - Removes geometry outside the view frustum

6. Rasterization (Fixed-Function)
   - Converts triangles to fragments (candidate pixels)
   - Interpolates vertex outputs across triangle surface

7. Fragment / Pixel Shader (Programmable) ★
   - Per-fragment color computation
   - Texture sampling, lighting, effects

8. Output Merger (Fixed-Function)
   - Depth test, stencil test, blending
   - Writes final color to framebuffer

★ = Most commonly written by game developers
```

### Shader Languages

| Language | API / Engine | Syntax Base | Key Notes |
|----------|-------------|-------------|-----------|
| **GLSL** | OpenGL, WebGL, Vulkan (via SPIR-V) | C-like | Most portable; used by Godot's code shaders, WebGL, Shadertoy |
| **HLSL** | DirectX, Unity, Unreal | C-like | Microsoft ecosystem; Unity compiles HLSL to platform targets |
| **Godot Shading Language** | Godot Engine | GLSL-like | Simplified GLSL with engine-specific built-ins; compiles to GLSL/HLSL |
| **ShaderLab** | Unity | Declarative wrapper | Unity's container format; embeds HLSL/CG shader code inside property/pass blocks |
| **Metal Shading Language** | Apple platforms | C++14-based | iOS/macOS only; Unity/Godot cross-compile to it |
| **WGSL** | WebGPU | Rust-like | Emerging standard for web GPU; replaces WebGL GLSL |
| **SPIR-V** | Vulkan | Binary IR | Intermediate representation; authored in GLSL/HLSL, compiled to SPIR-V |

**Visual shader editors** (Godot VisualShader, Unity Shader Graph, Unreal Material Editor) let you build shaders with node graphs instead of code. They compile to the same shader languages under the hood. Good for prototyping and for artists; code shaders offer more control and are easier to version-control.

### Data Flow: Uniforms, Varyings, Attributes

Understanding how data moves through the shader pipeline is fundamental:

**Attributes (Vertex Inputs)**
- Per-vertex data stored in vertex buffers
- Position, normal, UV, color, tangent, bone weights
- Only accessible in the vertex shader
- GLSL: `in vec3 aPosition;` / HLSL: declared in input struct

**Uniforms (Global Constants)**
- Same value for every vertex/fragment in a draw call
- Set from CPU code each frame
- Textures, matrices, time, colors, parameters
- GLSL: `uniform float uTime;` / HLSL: `cbuffer` or standalone
- This is how you control shaders from game code (e.g., dissolve threshold, hit flash intensity)

**Varyings / Interpolants**
- Data passed from vertex shader to fragment shader
- Automatically interpolated across the triangle during rasterization
- UVs, world position, normals, custom values
- GLSL: `out` in vertex, `in` in fragment / HLSL: semantics in structs

```
CPU (Game Code)
  │
  ├─→ Uniforms (same for all vertices/pixels): time, textures, matrices, parameters
  │
  └─→ Attributes (per-vertex): position, normal, UV, color
         │
         ▼
    Vertex Shader
         │
         ├─→ gl_Position (clip-space position → rasterizer)
         │
         └─→ Varyings (interpolated across triangle)
                │
                ▼
          Fragment Shader
                │
                └─→ Output Color (RGBA → framebuffer)
```

### Coordinate Spaces

Shaders frequently transform positions between these spaces. Each space is useful for different operations:

| Space | Origin | Use Case |
|-------|--------|----------|
| **Model / Object** | Center of the mesh | Vertex displacement, local effects |
| **World** | Scene origin (0,0,0) | Lighting, distance calculations, triplanar mapping |
| **View / Camera / Eye** | Camera position | Fog, depth-based effects, view-dependent lighting |
| **Clip** | After projection matrix | Vertex shader output; GPU clips to [-1,1] (or [0,1]) |
| **NDC (Normalized Device)** | Post perspective divide | Clip.xyz / Clip.w; [-1,1] on all axes |
| **Screen / Viewport** | Top-left pixel (0,0) | Post-processing, UI overlay, screen-space effects |

**Transformation chain:**

```
Model Space ──[Model Matrix]──→ World Space ──[View Matrix]──→ View Space
     ──[Projection Matrix]──→ Clip Space ──[Perspective Divide]──→ NDC
     ──[Viewport Transform]──→ Screen Space
```

The **Model-View-Projection (MVP) matrix** combines the first three transforms. Most vertex shaders apply this in one multiply: `gl_Position = uMVP * vec4(aPosition, 1.0);`

---

## Essential Game Shaders

Each effect below includes what it does, how it works technically, and where it's used.

### 1. Outline / Silhouette

**What it does:** Draws a colored border around objects, commonly used in cel-shaded games, selection highlights, and accessibility features.

**Technique A — Inverted Hull (Object-Space)**

The most common real-time outline method. Render the mesh twice:
1. **First pass:** Render the mesh normally (front faces)
2. **Second pass:** Render back faces only, scaled outward along vertex normals, with a flat color (usually black)

```glsl
// Vertex shader (outline pass)
vec3 expandedPos = aPosition + aNormal * uOutlineWidth;
gl_Position = uMVP * vec4(expandedPos, 1.0);
```

**Pros:** Simple, fast, works per-object. **Cons:** Doesn't work well on hard edges or flat surfaces; outline thickness varies with camera distance (fixable by dividing width by clip-space w).

**Technique B — Post-Process Edge Detection (Screen-Space)**

Render depth and/or normal buffers, then apply edge detection in a full-screen pass:
- **Sobel operator:** Convolves depth/normal buffer with 3x3 kernels to detect gradients
- **Roberts Cross:** Simpler 2x2 kernel, lower quality but faster
- **Laplacian:** Detects all edges (not directional)

```glsl
// Fragment shader — Sobel on depth buffer
float depthCenter = texture(uDepthTex, vUV).r;
float depthLeft   = texture(uDepthTex, vUV - vec2(uTexelSize.x, 0.0)).r;
float depthRight  = texture(uDepthTex, vUV + vec2(uTexelSize.x, 0.0)).r;
// ... compute gradient magnitude, threshold to produce edge
```

**Pros:** Uniform line width, catches all silhouettes including intersections. **Cons:** Requires depth/normal render targets; can produce artifacts at depth discontinuities.

**Technique C — Normals + Depth Combined**

Best results come from combining depth edges (silhouette) with normal edges (surface detail). Weight each contribution and threshold.

### 2. Dissolve

**What it does:** Makes an object appear to burn, disintegrate, or materialize by progressively revealing/hiding pixels based on a noise pattern.

**How it works:**

1. Sample a noise texture (Perlin, simplex, or cellular) at each fragment
2. Compare the noise value against a `uDissolveThreshold` uniform (0.0 = fully visible, 1.0 = fully dissolved)
3. Discard fragments where `noise < threshold`
4. Near the threshold boundary, apply an emission color for a glowing edge

```glsl
// Fragment shader
float noise = texture(uNoiseTex, vUV).r;
float edge = smoothstep(uThreshold, uThreshold + uEdgeWidth, noise);

if (noise < uThreshold) discard;

vec3 edgeColor = mix(uEdgeColor, baseColor.rgb, edge);
fragColor = vec4(edgeColor, 1.0);
```

**Variations:**
- **Directional dissolve:** Use UV.y (or world position) instead of noise for top-to-bottom wipe
- **Edge emission:** Add HDR bloom-friendly values at the dissolve boundary
- **Dual-texture:** Blend between two surfaces during the dissolve

### 3. Water

**What it does:** Simulates water surfaces with motion, reflection, refraction, and foam.

**Core components:**

**UV Scrolling:** Pan normal map UVs over time in two directions to simulate surface motion. Layer two normal maps at different scales and speeds for complexity.

```glsl
vec2 uv1 = vUV + uTime * vec2(0.03, 0.02);
vec2 uv2 = vUV + uTime * vec2(-0.02, 0.04);
vec3 normal = normalize(texture(uNormalMap1, uv1).rgb + texture(uNormalMap2, uv2).rgb - 1.0);
```

**Vertex Displacement:** Offset vertices along Y using a sum of sine waves (Gerstner waves for realistic ocean) or noise textures. This creates actual geometric waves.

**Refraction:** Sample the scene behind the water surface using screen-space UVs, offset by the water normal. Uses a grab pass or transparent render target.

**Reflection:** Either use a reflection probe (cubemap), screen-space reflections (SSR), or a planar reflection camera. Fresnel determines the blend between reflection and refraction — more reflection at grazing angles, more refraction when looking straight down.

**Foam/Shoreline:** Compare water depth with scene depth. Where the difference is small (objects intersecting water), blend in a foam texture. Uses the depth buffer.

**Caustics:** Project an animated caustic texture onto surfaces below the water, typically using world-space XZ coordinates and a scrolling offset.

### 4. Fire / Flames

**What it does:** Creates the appearance of flames, from torch fires to explosions.

**Noise-based approach (most common in shaders):**

1. Sample 2-3 layers of noise at different scales and scroll speeds (upward for fire)
2. Combine noise layers multiplicatively or additively
3. Apply a vertical gradient mask (strongest at bottom, fading at top)
4. Map the combined value through a color ramp (black → red → orange → yellow → white)
5. Optionally apply vertex displacement for flickering geometry

```glsl
// Fragment shader — procedural fire
vec2 fireUV = vUV + vec2(0.0, -uTime * 0.5); // scroll upward
float n1 = snoise(fireUV * 4.0);
float n2 = snoise(fireUV * 8.0 + 100.0);
float noise = n1 * 0.6 + n2 * 0.4;
noise *= (1.0 - vUV.y); // vertical fade

vec3 fireColor = mix(vec3(1.0, 0.0, 0.0), vec3(1.0, 1.0, 0.0), noise);
float alpha = smoothstep(0.1, 0.5, noise);
fragColor = vec4(fireColor, alpha);
```

**Particle-based fires** (covered in Particle Systems section) are more common in production; shader-based fire is used for stylized looks or when particles are too expensive.

### 5. Cel / Toon Shading

**What it does:** Makes 3D objects look hand-drawn or cartoon-like by quantizing smooth lighting into discrete bands.

**How it works:**

1. Compute standard diffuse lighting: `NdotL = dot(normal, lightDir)`
2. Instead of using NdotL directly (which gives smooth gradients), quantize it into steps:

```glsl
// Quantize to N bands
float bands = 3.0;
float toon = floor(NdotL * bands) / bands;
vec3 color = baseColor * toon;
```

3. For specular highlights, compute Blinn-Phong specular, then apply a hard step function instead of smooth falloff:

```glsl
float spec = pow(max(dot(halfDir, normal), 0.0), uShininess);
spec = step(0.5, spec); // Hard cutoff instead of smooth falloff
```

4. **Combine with outlines** (inverted hull or post-process) for the full cel-shaded look.

**Variations:**
- **Ramp texture:** Instead of `floor()`, sample a 1D gradient texture with NdotL as the UV. This gives artists full control over the number of bands and their colors.
- **Rim lighting:** Add Fresnel-based rim light for extra cartoon pop.
- **Hatching:** Replace flat color bands with cross-hatch textures for a hand-drawn style.

### 6. Hologram / Glitch

**What it does:** Creates sci-fi holographic projections with scanlines, jitter, and color fringing.

**Components:**

**Scanlines:** Horizontal lines that modulate brightness based on screen-space or object-space Y coordinate:

```glsl
float scanline = sin(vWorldPos.y * uScanlineFreq + uTime * uScrollSpeed);
scanline = scanline * 0.5 + 0.5; // remap to [0,1]
color *= mix(0.7, 1.0, scanline);
```

**Vertex Displacement (Jitter):** Randomly offset vertices horizontally at intervals to create the "glitch" jump:

```glsl
float glitch = step(0.98, fract(sin(floor(uTime * 10.0) * 43758.5453)));
position.x += glitch * sin(position.y * 50.0) * 0.05;
```

**Chromatic Aberration (Color Separation):** Sample the texture three times with slightly offset UVs for R, G, and B channels:

```glsl
float r = texture(uTex, vUV + vec2(uOffset, 0.0)).r;
float g = texture(uTex, vUV).g;
float b = texture(uTex, vUV - vec2(uOffset, 0.0)).b;
fragColor = vec4(r, g, b, 1.0);
```

**Fresnel Glow:** Add edge glow using the Fresnel term (1.0 - dot(viewDir, normal)) to make edges brighter, suggesting a projected hologram.

**Random Horizontal Slicing:** Divide the screen into horizontal bands and randomly shift them left/right for glitch-bar effects.

### 7. CRT / Retro

**What it does:** Simulates the look of old cathode-ray tube monitors — scanlines, screen curvature, phosphor glow, and analog artifacts.

**Components:**

**Scanlines:** Darken every other row (or every Nth row) based on screen-space Y position:

```glsl
float scanline = sin(gl_FragCoord.y * 3.14159) * 0.5 + 0.5;
color *= mix(0.85, 1.0, scanline);
```

**Screen Curvature (Barrel Distortion):** Remap UVs to simulate a curved screen surface:

```glsl
vec2 curvedUV = vUV * 2.0 - 1.0;
curvedUV *= 1.0 + dot(curvedUV, curvedUV) * uCurvature;
curvedUV = curvedUV * 0.5 + 0.5;
// Discard if outside [0,1] (rounded corners)
if (curvedUV.x < 0.0 || curvedUV.x > 1.0 || curvedUV.y < 0.0 || curvedUV.y > 1.0) discard;
```

**Chromatic Aberration:** Same as hologram — offset R/G/B channel samples, but typically stronger at screen edges.

**Phosphor Glow:** Simulate the RGB phosphor dot pattern of a CRT by modulating color channels based on sub-pixel position. CRT-Royale is the gold standard here, modeling electron beam behavior and phosphor response.

**Vignette:** Darken edges using distance from screen center: `float v = 1.0 - length(vUV - 0.5) * uVignetteStrength;`

**Pixel-perfect note:** Classic games were designed for CRT displays, which naturally blended pixels through phosphor glow. Nearest-neighbor integer scaling on modern displays is technically accurate but can look overly sharp and aliased. CRT shaders restore the original "feel" of the art.

**Notable implementations:** CRT-Royale (physically accurate), CRT-Geom (configurable aperture grille), CRT-Easymode (lightweight), CRT-Lottes (slot mask + bloom).

### 8. Damage Flash / Hit

**What it does:** Briefly flashes an object white or red when it takes damage, providing instant visual feedback.

**Approach A — Color Override:**

```glsl
// Fragment shader
vec3 baseColor = texture(uDiffuse, vUV).rgb;
vec3 flashColor = vec3(1.0, 1.0, 1.0); // white flash
vec3 finalColor = mix(baseColor, flashColor, uFlashIntensity);
fragColor = vec4(finalColor, 1.0);
```

`uFlashIntensity` is set to 1.0 on hit, then decays to 0.0 over ~100-200ms using a lerp or exponential decay on the CPU.

**Approach B — Additive White:**

```glsl
vec3 finalColor = baseColor + vec3(uFlashIntensity);
```

This preserves some detail even during flash, rather than going fully white.

**Approach C — Shader swap:** Some engines simply swap to a solid-white material for one frame, then swap back. Simple but effective.

**Best practice:** Combine with hit-stop (freeze frame) and screen shake for maximum "juice."

### 9. Blur Effects

**What they do:** Soften the image for depth of field, motion blur, UI backgrounds, or dream/flashback sequences.

**Box Blur:**
Average all pixels in an NxN kernel. Simple to implement, but produces boxy artifacts and scales poorly with radius.

```glsl
vec4 color = vec4(0.0);
for (int x = -N; x <= N; x++) {
    for (int y = -N; y <= N; y++) {
        color += texture(uTex, vUV + vec2(x, y) * uTexelSize);
    }
}
color /= float((2*N+1) * (2*N+1));
```

**Gaussian Blur:**
Weights samples by a bell curve (Gaussian distribution). Higher quality than box blur. The key optimization is **separability** — a 2D Gaussian can be decomposed into two 1D passes (horizontal then vertical), reducing samples from N^2 to 2N.

```glsl
// Horizontal pass (vertical pass is identical but offsets in Y)
float weights[5] = float[](0.227, 0.194, 0.122, 0.054, 0.016);
vec4 color = texture(uTex, vUV) * weights[0];
for (int i = 1; i < 5; i++) {
    color += texture(uTex, vUV + vec2(uTexelSize.x * float(i), 0.0)) * weights[i];
    color += texture(uTex, vUV - vec2(uTexelSize.x * float(i), 0.0)) * weights[i];
}
```

**Further optimization:** Sample between texels and exploit hardware bilinear filtering to get two samples for the cost of one texture fetch.

**Radial Blur:**
Samples along lines radiating from a center point. Creates a "zoom" or "speed" effect. Each fragment samples N points along the line from itself to the center.

**Motion Blur:**
Uses per-pixel velocity vectors (from current vs. previous frame positions) to blur along the direction of movement. Requires a velocity buffer.

### 10. Color Grading / LUT

**What it does:** Remaps all rendered colors through a lookup table, enabling cinematic color correction, day/night transitions, mood shifts.

**How it works:**

A **3D LUT (Look-Up Table)** is a 3D color cube (typically 16x16x16 or 32x32x32) stored as a 2D texture strip. Given an input color (R, G, B), use those values as coordinates into the 3D table to look up the output color.

**Workflow:**
1. Start with a "neutral" LUT (identity mapping — input = output)
2. Screenshot your game, paste the neutral LUT into the image
3. Apply color adjustments in Photoshop/GIMP (curves, hue/saturation, color balance)
4. Export just the modified LUT
5. In your shader, sample the LUT using the rendered pixel color as UV coordinates

```glsl
// Simplified 2D LUT lookup (assuming 16x16x16 LUT stored as 256x16 strip)
vec3 gradedColor = texture(uLUT, lutCoords).rgb;
fragColor = vec4(gradedColor, 1.0);
```

**Advantages:** Any color transformation an artist can do in Photoshop becomes a single texture lookup at runtime — virtually free performance cost. Can blend between multiple LUTs for transitions (day→night, normal→underwater).

### 11. Pixelation

**What it does:** Renders the scene at a lower resolution and upscales with nearest-neighbor filtering for a retro pixel-art look.

**How it works:**

**Method A — Render target downscale:**
1. Render the scene to a framebuffer at reduced resolution (e.g., 320x180)
2. Display it fullscreen using a quad with `GL_NEAREST` (nearest-neighbor) texture filtering
3. No shader code needed beyond the render target setup

**Method B — Shader-based:**
```glsl
// Snap UVs to a grid
float pixelSize = 1.0 / uPixelCount;
vec2 snappedUV = floor(vUV / pixelSize) * pixelSize;
fragColor = texture(uTex, snappedUV);
```

**Pixel-perfect tip:** For consistent pixel sizes, use integer scaling factors. A 320x180 render target displayed at 1920x1080 = exactly 6x scale with no sub-pixel artifacts.

**Combine with:** CRT shader, color palette reduction (posterization), or dithering for full retro authenticity.

### 12. Force Field / Shield

**What it does:** Creates a transparent, glowing sci-fi energy barrier that reacts to intersections with objects and highlights edges.

**Key components:**

**Fresnel / Rim Glow:**
```glsl
float fresnel = 1.0 - abs(dot(viewDir, normal));
fresnel = pow(fresnel, uFresnelPower);
```
This makes edges of the sphere more opaque/bright than the center, creating the characteristic shield look.

**Intersection Highlighting:**
Compare the fragment's depth with the scene depth buffer. Where the shield mesh is close to other geometry, brighten the color:

```glsl
float sceneDepth = texture(uDepthTex, screenUV).r;
float shieldDepth = gl_FragCoord.z;
float intersection = 1.0 - saturate((sceneDepth - shieldDepth) * uIntersectionScale);
```

**Scrolling Pattern:** Overlay a hexagonal or circuit-board pattern texture, scrolled or pulsed over time using UV manipulation.

**Hit Ripples:** On impact, pass hit position and time to the shader. Compute expanding rings:

```glsl
float dist = distance(vWorldPos, uHitPoint);
float ring = sin((dist - uTime * uRippleSpeed) * uRippleFreq) * exp(-dist * uFalloff);
```

**Combine:** `finalAlpha = max(fresnel, max(intersection, ring)) * uShieldOpacity;`

---

## 2D Lighting

### Normal Maps for 2D Sprites

Normal maps bring the illusion of depth and volume to flat 2D sprites by encoding surface direction information in an RGB texture.

**How normal maps work:**
- Each pixel's RGB value encodes the XYZ direction the surface faces at that point
- R = X direction (left/right), G = Y direction (up/down), B = Z direction (toward camera)
- A flat surface facing the camera is encoded as (128, 128, 255) — the characteristic blue/purple color of normal maps
- The shader reads this normal, combines it with light position, and calculates shading using standard lighting math (e.g., Lambert diffuse: `max(dot(normal, lightDir), 0.0)`)

**Creating normal maps for 2D art:**
- **Manual painting:** Paint normals by hand in specialized tools like SpriteIlluminator or Laigter (free, open-source)
- **Auto-generation:** Tools like NormalMap Online, Sprite DLight, or GIMP plugins can generate approximate normals from diffuse sprites using edge detection and height inference
- **3D pre-render:** If sprites are rendered from 3D models (like Pillars of Eternity), export normal maps alongside diffuse maps during the render

### Point Lights and Directional Lights in 2D

**Point Light shader logic:**
```glsl
vec3 lightDir = normalize(vec3(uLightPos.xy - vWorldPos.xy, uLightHeight));
vec3 normal = texture(uNormalMap, vUV).rgb * 2.0 - 1.0;
float diffuse = max(dot(normal, lightDir), 0.0);
float attenuation = 1.0 / (1.0 + uAttenuation * length(uLightPos.xy - vWorldPos.xy));
vec3 litColor = baseColor.rgb * uLightColor * diffuse * attenuation;
```

**Directional Light:** Same as point light but with a fixed direction vector and no attenuation.

**Multiple lights:** Either loop over lights in the shader (forward rendering) or use a light map / deferred approach where each light renders into a light accumulation buffer.

### Light2D in Godot

Godot provides built-in 2D lighting through the `PointLight2D` and `DirectionalLight2D` nodes:
- Sprites need `CanvasTexture` with a normal map assigned
- Light nodes have range, energy, color, shadow, and blend mode properties
- Shadows are cast by `LightOccluder2D` nodes (polygonal shapes)
- The normal map must be assigned either through the material's `CanvasItemMaterial` or via a custom shader

For animated sprites in Godot, assigning normal maps requires a shader because the built-in material system doesn't natively switch normal maps per animation frame. A common pattern is a shader that reads both diffuse and normal from sprite sheets with matching layouts.

### Dynamic Shadows in 2D

**Shadow casting approaches:**
1. **Raycasting from light source:** Cast rays from the light to occluder edges; the shadow is the area behind occluders that rays can't reach. This creates hard shadows.
2. **Shadow maps (1D):** Render the scene from the light's perspective into a 1D texture (distance to nearest occluder at each angle). In the main pass, compare each fragment's distance to the light against the shadow map value.
3. **Signed distance fields:** Precompute SDF of occluders; march through the SDF from light to fragment to determine shadow.

**Godot:** Uses `LightOccluder2D` nodes with polygon shapes. Shadows are rendered using a GPU-based approach with configurable softness (PCF filtering) and color.

**Unity:** 2D shadows via the Universal Render Pipeline (URP) 2D Renderer, with `ShadowCaster2D` components on sprites. Supports composite shadows and self-shadowing.

---

## Particle Systems

### Architecture Overview

A particle system manages the lifecycle of many small, simple objects (particles) that together create complex visual effects. The three core stages are:

1. **Emission:** Generate new particles from an emitter shape with initial properties
2. **Simulation:** Update each particle's position, velocity, color, size, rotation over time
3. **Rendering:** Draw each particle (usually as a camera-facing quad / billboard)

### Emitter Types

| Emitter Shape | Description | Common Use |
|---------------|-------------|------------|
| **Point** | All particles spawn at a single position | Sparks, magic cast point |
| **Box** | Random position within a rectangular volume | Dust, ambient particles, snow |
| **Sphere** | Random position on or within a sphere surface | Explosions, shockwaves, auras |
| **Circle/Ring** | Random position on a circle or ring | Portal effects, ground impact rings |
| **Line/Edge** | Random position along a line segment | Waterfall edge, sword slash trail |
| **Mesh Surface** | Random position on a mesh's triangles | Dissolve, aura around character |
| **Cone** | Random direction within a cone | Flamethrower, spotlight dust |

### Particle Properties

Each particle typically carries:

| Property | Description | Animation |
|----------|-------------|-----------|
| **Position** | World-space location | Updated by velocity each frame |
| **Velocity** | Direction and speed | Modified by gravity, drag, forces |
| **Lifetime** | How long it lives (seconds) | Fixed at spawn + random variance |
| **Age** | Current time alive | Incremented each frame |
| **Color** | RGBA value | Color-over-lifetime curve (e.g., yellow → red → black for fire) |
| **Size** | Scale of the sprite/quad | Size-over-lifetime curve (e.g., grow then shrink) |
| **Rotation** | Angle of the billboard | Angular velocity (constant or over lifetime) |
| **Alpha** | Transparency | Fade in at birth, fade out at death |

**Over-lifetime curves** are the key to making particles look good. A simple linear fade-out looks mechanical; an ease-in-out curve looks natural. Most engines provide curve editors for all properties.

### GPU vs. CPU Particles

| Aspect | CPU Particles | GPU Particles |
|--------|--------------|---------------|
| **Simulation** | Main thread or job system | Compute shader on GPU |
| **Data transfer** | Vertices uploaded every frame | Data stays in VRAM |
| **Particle count** | Hundreds to low thousands | Hundreds of thousands to millions |
| **Flexibility** | Full access to game state, collision, AI | Limited to shader-accessible data |
| **Sorting** | Easy (std::sort) | Complex (bitonic sort on GPU) |
| **Best for** | Gameplay-interactive particles | Ambient, weather, large-scale VFX |

**GPU particle pipeline:**
1. **Emit compute shader:** Writes new particles to a buffer
2. **Simulate compute shader:** Updates position, velocity, lifetime, kills dead particles
3. **Indirect draw:** GPU sets draw call count (no CPU readback needed)
4. **Render:** Vertex shader reads particle buffer, generates billboards

GPU particles can achieve 1M+ particles at 60 FPS on a GTX 1080 class GPU with only 2 dispatch calls and 1 indirect draw call.

### Sub-Emitters

Sub-emitters are secondary particle systems triggered by events on parent particles:

| Trigger | Example |
|---------|---------|
| **On Birth** | Trail particles behind a projectile |
| **On Death** | Debris from an exploding firework |
| **On Collision** | Sparks when a bullet hits metal |
| **On Lifetime** | Smoke starts after fire particle reaches 50% age |

**Best practices:**
- Keep sub-emitter particle counts low (5-20 per trigger event)
- Short lifetimes to prevent accumulation
- Max 2 levels of nesting (sub-emitters of sub-emitters get expensive fast)
- Profile regularly — sub-emitters multiply particle counts rapidly

### Common Effects Cookbook

| Effect | Key Settings |
|--------|-------------|
| **Fire** | Cone emitter (narrow), velocity up, color: white→yellow→red→black, size grows, alpha fades, noise turbulence, additive blending |
| **Smoke** | Follows fire, larger/slower particles, color: dark gray→transparent, size grows significantly, drag force, normal blending |
| **Explosion** | Sphere burst (high initial velocity), gravity, sub-emitters for sparks + smoke + debris, short lifetime (0.3-1s), size curve: large→shrink |
| **Sparks** | Point emitter, high initial velocity + random direction, gravity, small size, color: white→orange, short lifetime (0.2-0.5s), stretched billboard |
| **Magic / Spell** | Circle/spiral emitter, orbit velocity, color: spell-themed (blue, green, purple), glow/additive blend, trails, no gravity |
| **Rain** | Box emitter (wide, above camera), velocity straight down + slight wind, stretched billboard, splash sub-emitter on collision, very high count |
| **Snow** | Similar to rain but slower, noise-based drift, no stretch, rotation, larger size |
| **Dust Motes** | Box emitter (scene volume), very slow velocity, noise turbulence, tiny size, long lifetime, low alpha |
| **Blood** | Point emitter at hit location, velocity in hit direction, gravity, color: dark red, splat sub-emitter on collision with ground |
| **Heal / Buff** | Sphere emitter (around character), velocity upward + inward, color: green/gold, additive blend, spiral motion |
| **Trails** | Ribbon renderer (not billboard), follows object, width tapers over lifetime, fades alpha, used for swords, projectiles, motion paths |

---

## Post-Processing

Post-processing effects are applied after the scene is rendered to a framebuffer. They operate on the full-screen image as a 2D texture, making them shader-only (fragment shader on a full-screen quad).

### Bloom

**What it does:** Makes bright areas glow, simulating how real cameras and eyes perceive intense light.

**Implementation (standard approach):**
1. **Threshold pass:** Extract pixels brighter than a threshold into a separate buffer. `vec3 bright = max(color - vec3(uThreshold), 0.0);`
2. **Downsample + blur:** Progressively downsample the bright buffer (half resolution each step) and apply Gaussian blur at each level. Typically 4-6 mip levels.
3. **Upsample + composite:** Blend the blurred mip chain back together, then add to the original scene.

**Why downsampling matters:** Blurring at full resolution is expensive. Each downsample level effectively doubles the blur radius for free. The multi-resolution approach (sometimes called "dual Kawase blur") gives wide, soft bloom cheaply.

**HDR requirement:** Bloom works best with HDR rendering. In LDR (0-1 color range), there's no way to distinguish "bright" from "white." HDR values above 1.0 drive bloom intensity naturally.

### Vignette

**What it does:** Darkens the edges of the screen, focusing attention on the center. Simulates lens optical falloff.

```glsl
vec2 centered = vUV - 0.5;
float vignette = 1.0 - dot(centered, centered) * uVignetteStrength;
vignette = clamp(vignette, 0.0, 1.0);
color *= vignette;
```

Cheap effect — just a distance calculation. Often combined with other post-processing for cinematic look.

### Chromatic Aberration

**What it does:** Simulates lens color fringing by separating R, G, B channels spatially.

```glsl
vec2 dir = vUV - 0.5; // Direction from center
float r = texture(uTex, vUV + dir * uAberration).r;
float g = texture(uTex, vUV).g;
float b = texture(uTex, vUV - dir * uAberration).b;
```

Typically strongest at edges (scaled by distance from center). Subtle amounts add realism; heavy amounts create sci-fi/horror mood.

### Film Grain / Noise

**What it does:** Overlays animated noise to simulate film stock grain or add texture to flat-shaded scenes.

```glsl
float grain = fract(sin(dot(vUV + uTime, vec2(12.9898, 78.233))) * 43758.5453);
grain = (grain - 0.5) * uGrainIntensity;
color += grain;
```

Animate by varying the seed each frame (using time). Keep subtle (0.02-0.05 intensity) for cinematic feel; increase for horror or found-footage style.

### Screen-Space Ambient Occlusion (SSAO)

**What it does:** Darkens areas where surfaces are close together (corners, crevices, contact points), adding depth and grounding to 3D scenes without ray tracing.

**How it works (Crytek's original 2007 method + improvements):**

1. Render scene depth and normals to textures
2. For each pixel, generate a hemisphere of sample points oriented along the surface normal
3. For each sample, project it to screen space and compare its depth with the depth buffer
4. If the sample is deeper than the scene (occluded), count it as occluded
5. The occlusion factor darkens the ambient light at that pixel
6. Apply a blur pass to smooth the noisy result (using depth-aware bilateral blur to preserve edges)

**Sample count:** 16-64 samples per pixel is typical. Randomized kernel rotation reduces visible patterns but introduces noise, which the blur pass removes.

**Performance:** Expensive — one of the most costly post-processing effects. Render at half or quarter resolution and upscale with bilateral filtering. HBAO+ and GTAO are optimized variants used in modern engines.

**Invented by:** Vladimir Kajalin at Crytek, first used in Crysis (2007).

### Depth of Field

**What it does:** Blurs objects that are closer or farther than the focus distance, simulating camera lens behavior.

**Implementation:**

1. Compute **Circle of Confusion (CoC)** per pixel from the depth buffer:
   ```
   CoC = abs(aperture * focalLength * (focusDistance - depth)) / (depth * (focusDistance - focalLength))
   ```
   Simplified: `CoC = uCoC_Scale * abs(depth - uFocusDistance)`

2. Blur the scene proportionally to CoC. Larger CoC = more blur.
3. Composite sharp in-focus region with blurred near and far planes.

**Bokeh:** The shape of out-of-focus highlights. Circular aperture = round bokeh; hexagonal aperture = hexagonal bokeh. Can be simulated with shaped blur kernels or sprite-based scatter approaches.

**Performance consideration:** Large bokeh radius is expensive (4x fill cost for 2x radius). Render at half resolution and upsample for reasonable performance.

### Motion Blur

**What it does:** Smears the image in the direction of movement, simulating camera shutter behavior. Adds sense of speed.

**Per-object motion blur:**
1. In the vertex shader, compute current and previous frame positions (using current and previous MVP matrices)
2. Output velocity vector per pixel to a velocity buffer
3. In a post-processing pass, blur each pixel along its velocity vector

**Camera motion blur (simpler):** Apply a directional or radial blur based on camera movement delta. Cheaper but only captures camera motion, not object motion.

### Color Correction / Grading

Beyond LUT-based grading (covered in Essential Shaders #10), common corrections applied as post-processing:

- **Brightness/Contrast:** `color = (color - 0.5) * uContrast + 0.5 + uBrightness;`
- **Saturation:** Lerp between luminance (grayscale) and original color
- **White Balance:** Multiply by a temperature-based color shift
- **Tone Mapping:** Convert HDR to LDR. Common operators: Reinhard, ACES, Filmic. ACES is the current industry standard:
  ```glsl
  vec3 ACESFilm(vec3 x) {
      float a = 2.51, b = 0.03, c = 2.43, d = 0.59, e = 0.14;
      return clamp((x*(a*x+b))/(x*(c*x+d)+e), 0.0, 1.0);
  }
  ```

### God Rays / Volumetric Lighting

**What it does:** Simulates visible shafts of light (crepuscular rays) through fog, dust, or atmosphere. Creates dramatic, cinematic lighting.

**Screen-space implementation (most common in games):**

1. **Occlusion map:** Render light source full-bright; render all occluding geometry as black
2. **Radial blur:** From each pixel, march toward the light source position (in screen space), accumulating color samples. This creates streaks radiating from the light.
3. **Composite:** Blend the god ray texture with the main scene using additive blending

```glsl
// Radial blur toward light source
vec2 deltaUV = (vUV - uLightScreenPos) * uDensity / float(NUM_SAMPLES);
vec2 sampleUV = vUV;
float illumination = 1.0;
vec3 godRayColor = vec3(0.0);

for (int i = 0; i < NUM_SAMPLES; i++) {
    sampleUV -= deltaUV;
    godRayColor += texture(uOcclusionMap, sampleUV).rgb * illumination;
    illumination *= uDecay;
}
godRayColor *= uExposure / float(NUM_SAMPLES);
```

**Performance optimization:** Render at quarter resolution and upscale with blur. 64-128 samples is typical.

**Volumetric fog (physically-based alternative):** Ray-march through the scene volume, sampling a 3D density field and accumulating scattered light. More realistic but much more expensive. Godot 4 supports this natively with `VolumetricFog` nodes.

---

## Screen Effects / "Juice"

"Juice" refers to the collection of small effects that make games feel responsive, impactful, and alive. These are primarily implemented in game code (not shaders), but often combine with shader effects.

### Screen Shake

**What it does:** Briefly displaces the camera to emphasize impacts, explosions, or dramatic moments.

**Implementation patterns:**

**Random offset (simplest):**
```python
camera.offset = Vector2(
    randf_range(-intensity, intensity),
    randf_range(-intensity, intensity)
)
intensity *= decay_rate  # 0.8-0.9 per frame
```

**Perlin noise (smoother):**
```python
camera.offset = Vector2(
    noise.get_noise_1d(time * freq) * intensity,
    noise.get_noise_1d(time * freq + 100.0) * intensity
)
```

**Spring-damper (physically motivated):**
Apply an impulse to the camera, then simulate a spring returning it to center. Creates natural oscillation and overshoot.

**Decay curves:**
- **Linear:** `intensity -= decay * dt` (mechanical feel)
- **Exponential:** `intensity *= pow(0.9, dt * 60)` (natural, most common)
- **Critically damped spring:** Smoothest, no oscillation past zero

**Design language:** Define an intensity scale (1-5) and assign meanings:
- Level 1: Player footstep (barely perceptible)
- Level 2: Melee hit
- Level 3: Explosion nearby
- Level 4: Large explosion
- Level 5: Earthquake, boss attack (use sparingly)

**Common mistake:** Too much shake or shake that lasts too long causes motion sickness. Always offer a "reduce screen shake" accessibility option.

### Hit Stop / Freeze Frames

**What it does:** Pauses or slows the game for a split second on impact to emphasize the hit. Originally popularized by fighting games (the term comes from Guilty Gear).

**Implementation:**

```python
# On hit:
Engine.time_scale = 0.0  # Complete freeze
await get_tree().create_timer(0.05).timeout  # 50ms of freeze
Engine.time_scale = 1.0  # Resume
```

**Refinements:**
- **Partial slowdown:** `time_scale = 0.1` instead of 0.0 — maintains some motion
- **Selective freeze:** Only freeze the attacker and target, not the entire scene. Implement per-entity time scales.
- **Animation hold:** Instead of freezing time, hold the current animation frame on the impact keyframe for extra frames
- **Ease-out resume:** Don't snap back to full speed; ease from 0.0 → 1.0 over 50-100ms

**Duration matters:** 30-80ms is the sweet spot for melee hits. Longer than 150ms starts feeling like lag. Fighting games use 5-15 frames of hitstop.

### Time Slow (Bullet Time)

**What it does:** Slows the entire game (or part of it) to a fraction of normal speed for dramatic effect or gameplay advantage.

**Implementation:**

The key architectural requirement is that **every timer, velocity, and animation in the game must be multiplied by a time scale factor.** This should be designed into the engine from the start.

```python
# Global approach
var game_speed: float = 1.0

func _process(delta):
    var scaled_delta = delta * game_speed
    # All game logic uses scaled_delta
```

**Common design patterns:**
- **Player exception:** Player moves at 0.5x speed while everything else is at 0.1x — feels like superhuman reflexes
- **Radial falloff:** Objects near the player are slower; objects far away are normal speed (used in Superhot, Max Payne)
- **Duration limit:** Drain a meter/resource while slow-mo is active to prevent abuse

**Best practice from Gamasutra:** Treat slow-mo like a hit-pause — if you leave it going too long or make it too extreme, it gives players time to notice how empty the world looks when nothing moves. Use sparingly and purposefully.

### Camera Zoom / Punch

**What it does:** Brief camera zoom (in or out) synchronized with impacts or dramatic moments.

**Implementation:**
```python
# Zoom punch on big hit
camera.zoom = original_zoom * 1.1  # 10% punch in
tween.tween_property(camera, "zoom", original_zoom, 0.2).set_ease(Tween.EASE_OUT)
```

**Combine with:** Screen shake (zoom punch + shake = very punchy hits), hit stop (zoom holds during freeze).

### Flash Effects

**What it does:** Briefly overlays a color (usually white) over the entire screen for impacts, transitions, or lightning.

**Screen flash (post-process overlay):**
```glsl
vec3 finalColor = mix(sceneColor, vec3(1.0), uFlashIntensity);
```

**Directional flash:** Flash from the direction of the hit using a gradient or radial mask.

**Damage indicator:** Red flash at screen edges (typically a vignette-like mask with red tint) to indicate the player is being hit. Common in FPS games.

### Distortion Waves

**What it does:** A ripple or shockwave emanates from an impact point, distorting the screen.

**Implementation (post-process):**

1. Pass the impact position (screen space) and elapsed time to the shader
2. For each pixel, compute distance from the impact point
3. If the distance matches the current wave radius (expanding ring), offset the UV

```glsl
float dist = distance(vUV, uImpactPos);
float waveRadius = uTime * uWaveSpeed;
float waveDelta = abs(dist - waveRadius);
float wave = smoothstep(uWaveWidth, 0.0, waveDelta);
vec2 dir = normalize(vUV - uImpactPos);
vec2 distortedUV = vUV + dir * wave * uDistortionStrength;
fragColor = texture(uSceneTex, distortedUV);
```

**Use for:** Explosions, magical impacts, boss attacks, ground pounds.

---

## Learning Resources

### Interactive Platforms

**The Book of Shaders** (https://thebookofshaders.com/)
- By Patricio Gonzalez Vivo & Jen Lowe
- Free, interactive, browser-based GLSL tutorial
- Covers fragment shaders from basics through noise, patterns, and simulations
- Every example is editable inline — change code and see results instantly
- Translated into 12+ languages
- The best starting point for understanding shader math and thinking

**Shadertoy** (https://shadertoy.com/)
- Browser-based GLSL fragment shader playground
- Created by Inigo Quilez (also inventor of many SDF and noise techniques)
- Thousands of community shaders to study and modify
- Great for learning by reading others' code
- Limited to fragment shaders (no vertex control), but excellent for effects R&D
- "How to" guide at https://www.shadertoy.com/howto

**Shader-Learn** (https://www.shader-learn.com/)
- Interactive WebGL tutorial platform with live code editor
- Structured course format from beginner to advanced
- Hands-on exercises for fragment and vertex shaders

**3D Game Shaders for Beginners** (https://lettier.github.io/3d-game-shaders-for-beginners/)
- GitHub-hosted guide covering SSAO, depth of field, lighting, normal mapping, and more
- Explains techniques that apply to any game engine
- Code examples in GLSL with Panda3D, but concepts transfer everywhere

### YouTube Channels

**Freya Holmer** (@Acegikmo)
- *Math for Game Devs*: 4-part university course on YouTube — vectors, dot product, cross product, trigonometry, interpolation, with visual-driven teaching
- *Shaders for Game Devs*: Advanced course covering healthbars, SDFs, lighting models, PBR
- Created Shader Forge (Unity node-based shader editor)
- Known for exceptional visual explanations of mathematical concepts
- Community workbook for exercises: https://github.com/nucleartide/Shaders-for-Game-Devs-Workbook

**Acerola** (@Acerola_t)
- Deep-dive breakdowns of game graphics techniques
- Covers topics like edge detection, posterization, depth of field, bloom, toon shading
- Notable breakdown of Lethal Company's rendering pipeline
- Technical but accessible — explains the "why" behind each technique
- Created AcerolaFX (shader suite): https://github.com/GarrettGunnell/AcerolaFX

**Ben Cloward** (@BenCloward)
- Long-running HLSL shader tutorial series (beginner to advanced)
- Covers parallax mapping, global illumination, reflection/refraction, vertex animation
- Node-based shader graph tutorials for Unity and Unreal
- SIGGRAPH presenter on real-time shader creation
- Currently at Industrial Light & Magic; previously BioWare CG Supervisor

**The Art of Code** (Martijn Steinrucken / BigWings)
- Shadertoy-focused tutorials teaching GLSL and computer graphics algorithms
- "Shadertoy for absolute beginners" 4-part series
- Ray marching, procedural generation, SDF techniques

### Engine-Specific Documentation

**Godot Shader Docs:**
- Shading language reference: https://docs.godotengine.org/en/stable/tutorials/shaders/
- Visual Shader editor guide: https://docs.godotengine.org/en/stable/tutorials/shaders/visual_shaders.html
- ShaderV plugin (community): https://github.com/arkology/ShaderV — premade 2D effects (noise, blur, emboss, zoom)

**Unity Shader Graph:**
- Official tutorial: https://learn.unity.com/tutorial/introduction-to-shader-graph
- Daniel Ilett's beginner series: https://danielilett.com/2023-09-26-tut7-3-intro-to-shader-graph/
- Kodeco (formerly raywenderlich) guide: https://www.kodeco.com/3744978-shader-graph-in-unity-for-beginners

**LearnOpenGL:**
- Comprehensive OpenGL + GLSL tutorials: https://learnopengl.com/Getting-started/Shaders
- Covers the full pipeline from basic shaders through advanced lighting, PBR, and post-processing

### Blogs and Written Tutorials

**Harry Alisavakis** (https://halisavakis.com/)
- "My take on shaders" series covering water, glitch, dissolve, color grading, and many more
- Each post breaks down one effect with implementation details

**Cyanilux** (https://www.cyanilux.com/tutorials/)
- Shader Graph tutorials with step-by-step breakdowns
- Forcefield, water, toon shading, and procedural effects

**Ronja's Tutorials** (https://www.ronja-tutorials.com/)
- Extensive Unity shader tutorials covering basics through advanced post-processing

**Daniel Ilett** (https://danielilett.com/)
- Shader tutorials for Unity, Godot, and general graphics
- "10 Shaders Explained Quickly" series
- Image effects (blur, outline, color grading)
- Shader Showcase on itch.io with downloadable examples

**Roystan** (https://roystan.net/articles/)
- Toon shader tutorial (one of the best single resources for cel shading)
- Grass shader, water shader tutorials

---

## Optimization

### Instruction Count and ALU vs. Texture Ops

**ALU (Arithmetic Logic Unit) operations:** Math instructions (add, multiply, dot product, normalize). Modern GPUs execute these extremely fast — hundreds per clock cycle across all cores.

**Texture operations:** Reading from textures involves memory access, which is much slower than math. Each texture sample has latency (cache miss = hundreds of cycles). GPUs hide this latency by switching between thread groups, but excessive texture reads still bottleneck.

**Guidelines:**
- Prefer math over texture lookups when possible (procedural patterns vs. texture-based)
- Exception: Complex functions (pow, sin, cos, exp, log) can be replaced by lookup textures on mobile for better performance
- Use Unity/engine built-in functions (normalize, dot, reflect) — drivers optimize these better than hand-written equivalents
- Minimize dependent texture reads (where UV depends on a previous texture read)

### Overdraw and Fill Rate

**Fill rate** = pixels per second the GPU can write. **Overdraw** = how many times each pixel is written per frame.

```
Effective load = screen_pixels × shader_complexity × overdraw_factor
```

A 1080p screen has ~2M pixels. If your average overdraw is 3x (common with transparent particles, UI, post-processing), the GPU processes ~6M pixel shader invocations per frame.

**Reducing overdraw:**
- Sort opaque objects front-to-back (early-z rejection skips fragment shaders for occluded pixels)
- Minimize transparent/particle layers
- Use tighter meshes for particles (circles instead of full-screen quads)
- Reduce particle count and size
- Use stencil-based masking to skip unnecessary shader work

### Moving Work: Fragment → Vertex

The single most impactful optimization: any calculation that doesn't vary across a triangle's surface can be computed once per vertex instead of once per pixel. Since a mesh has far fewer vertices than rendered pixels, this is a huge win.

**Good candidates for vertex shader:**
- Light direction normalization (for directional lights)
- Fog factor computation
- Reflection vector
- UV transforms that are uniform across a face

**Must stay in fragment shader:**
- Texture sampling
- Per-pixel normal mapping
- Per-pixel lighting with normal maps
- Anything that requires per-pixel screen coordinates

### Precision

| Type | Bits | Range | Use Case |
|------|------|-------|----------|
| `float` / `highp` | 32 | ±3.4×10^38 | World-space positions, depth, complex math |
| `half` / `mediump` | 16 | ±65,504 | Colors, normals, directions, most shader math |
| `fixed` / `lowp` | 11 | [-2, 2] | Unit-length vectors, colors (limited engines) |

**Mobile GPUs have actual hardware support for half precision** — using it is both faster and uses less power. Desktop GPUs typically process `half` at the same speed as `float`, but mobile GPUs (Adreno, Mali, PowerVR) can process 2x the half-precision operations per cycle.

**Rules of thumb:**
- Use `half` for colors, normals, unit-length vectors, and most intermediate values
- Use `float` for world-space positions, UVs, depth values, and accumulation
- Vectorize half-precision data into `half4` where possible (some GPUs process scalar halfs inefficiently)

### Shader LOD (Level of Detail)

Apply simpler shaders to distant objects:
- **Close:** Full shader with normal mapping, specular, detail textures
- **Medium:** Diffuse + simple specular, no normal map
- **Far:** Unlit or vertex-lit only
- **Very far:** Flat color or imposter (pre-rendered billboard)

Unity supports shader LOD via `LOD` tags in ShaderLab. Godot requires manual material switching or `VisibilityNotifier` callbacks.

### When to Bake vs. Compute in Real-Time

| Technique | Bake | Real-Time |
|-----------|------|-----------|
| **Lighting (static)** | Lightmaps | Only for dynamic objects |
| **Ambient occlusion** | AO texture maps | SSAO (expensive, but works with dynamic scenes) |
| **Reflections** | Cubemap probes | SSR (expensive) or planar reflection (one extra render) |
| **Shadows** | Light/shadow maps | Shadow maps (standard), ray-traced (expensive) |
| **Normal maps** | Always baked from high-poly mesh | N/A (always a texture) |
| **Noise patterns** | Bake to 3D texture | Procedural in shader (flexible but costs ALU) |

**General rule:** If it doesn't change between frames, bake it. Real-time computation is for dynamic/interactive elements.

### Mobile Shader Constraints

Mobile GPUs (Adreno, Mali, PowerVR, Apple GPU) have specific limitations:

1. **Bandwidth-bound:** Memory bandwidth is scarce. Minimize texture size and count. Use compression (ASTC, ETC2).
2. **Tile-based rendering:** Mobile GPUs render in tiles. Avoid reading from the framebuffer mid-frame (transparency, refraction) — it forces a tile flush.
3. **No geometry shaders:** Not supported on many mobile GPUs. Use compute or vertex alternatives.
4. **Shader complexity budget:** Target under 128 ALU instructions per fragment shader. Complex branching is expensive.
5. **Avoid expensive functions:** `pow`, `exp`, `log`, `sin`, `cos`, `tan` — replace with lookup textures or polynomial approximations.
6. **Overdraw is the enemy:** Mobile fill rate is limited. Particle-heavy scenes with alpha blending will tank performance. Keep particle counts low (dozens, not hundreds).
7. **Fewer render targets:** Deferred rendering is possible but expensive. Forward rendering with limited lights is preferred.

---

## Procedural Noise in Shaders

Noise is the foundation of many shader effects — dissolve, fire, water, clouds, terrain, distortion, and organic animation.

### Noise Types

| Noise | Visual Character | Cost | Common Use |
|-------|-----------------|------|------------|
| **Value Noise** | Blocky, grid-aligned | Low | Basic variation, cheap alternatives |
| **Perlin / Gradient** | Smooth, organic, no grid artifacts | Medium | Fire, clouds, terrain, organic surfaces |
| **Simplex** | Like Perlin but less directional artifacts, works in any dimension | Medium | Same as Perlin; preferred for 3D/4D |
| **Worley / Cellular** | Cell-like, organic clusters | Higher | Caustics, cracked earth, biological patterns |
| **Curl Noise** | Divergence-free vector field | High | Fluid motion, smoke, particle advection |
| **FBM (Fractal Brownian Motion)** | Layered noise at multiple frequencies | N × base cost | Detail-rich textures (terrain, clouds, fire) |

### FBM (Fractal Brownian Motion)

The most important noise technique for game shaders. Layer multiple "octaves" of noise at increasing frequency and decreasing amplitude:

```glsl
float fbm(vec2 p) {
    float value = 0.0;
    float amplitude = 0.5;
    float frequency = 1.0;
    for (int i = 0; i < 6; i++) {
        value += amplitude * snoise(p * frequency);
        frequency *= 2.0;   // lacunarity
        amplitude *= 0.5;   // persistence (gain)
    }
    return value;
}
```

**Lacunarity** (frequency multiplier, typically 2.0) and **persistence** (amplitude multiplier, typically 0.5) control the character. Higher persistence = rougher; lower = smoother.

### Animating Noise

- **Time as extra dimension:** Use 3D noise with `snoise(vec3(uv, time))` for smooth temporal animation
- **UV scrolling:** Offset noise UVs by time: `snoise(uv + vec2(0.0, time * speed))`
- **Object/World space preferred:** Avoids flicker. Screen-space noise shimmers as objects move.
- **Domain warping:** Feed noise output as input to another noise function for organic, flowing distortion

### Precomputed vs. In-Shader Noise

**Precomputed (3D noise texture):**
- Sample via `texture(uNoise3D, vec3(uv, time))`
- One texture fetch vs. many ALU operations
- Limited resolution (typically 128^3)
- Good for mobile

**In-shader procedural:**
- Unlimited resolution and variation
- Animates in 4D (3D space + time) without memory
- More ALU-intensive
- Better for desktop/console

---

## Sources

### Shader Fundamentals
- [LearnOpenGL - Shaders](https://learnopengl.com/Getting-started/Shaders)
- [LearnOpenGL - Coordinate Systems](https://learnopengl.com/Getting-started/Coordinate-Systems)
- [MDN - GLSL Shaders](https://developer.mozilla.org/en-US/docs/Games/Techniques/3D_on_the_web/GLSL_Shaders)
- [3D Game Shaders for Beginners (GitHub)](https://github.com/lettier/3d-game-shaders-for-beginners)
- [Shader Programming Complete Graphics Guide 2025](https://generalistprogrammer.com/tutorials/shader-programming-complete-graphics-guide-2025)
- [Coordinate Spaces and Transformations - codinBlack](https://www.codinblack.com/coordinate-spaces-and-transformations-between-them/)
- [Shader Wikipedia](https://en.wikipedia.org/wiki/Shader)
- [Anton's OpenGL 4 Tutorials - Shaders](https://antongerdelan.net/opengl/shaders.html)
- [GPU Pipeline - Learn WGPU](https://sotrh.github.io/learn-wgpu/beginner/tutorial3-pipeline/)

### Game Shader Effects
- [Harry Alisavakis - Shader Series](https://halisavakis.com/my-take-on-shaders-stylized-water-shader/)
- [Daniel Ilett - 10 Shaders Explained Quickly](https://danielilett.com/2023-04-07-tut6-5-10-shaders-quickly/)
- [Cyanilux - Forcefield Shader Breakdown](https://www.cyanilux.com/tutorials/forcefield-shader-breakdown/)
- [Shield Shader with Intersection Highlight - Godot Shaders](https://godotshaders.com/shader/shield-shader-with-intersection-highlight/)
- [Cel Shading - Wikipedia](https://en.wikipedia.org/wiki/Cel_shading)
- [Roystan - Toon Shader Tutorial](https://roystan.net/articles/toon-shader/)
- [Cel Shading: Exploring Unique Shader Techniques](https://saturnmind.hashnode.dev/shaders-cel-shading)
- [Quentinw - Glitch Hologram Chromatic Aberration](https://quentinw.com/graphics/chromatic-aberration/)
- [3D Game Shaders - Chromatic Aberration](https://lettier.github.io/3d-game-shaders-for-beginners/chromatic-aberration.html)
- [HackerNoon - Four Elements Graphic Effects](https://hackernoon.com/the-four-elements-and-their-graphic-effects-exploring-shaders-in-a-2d-game)
- [CRT Shader - Babylon.js Medium](https://babylonjs.medium.com/retro-crt-shader-a-post-processing-effect-study-1cb3f783afbc)
- [Emulation Wiki - CRT Shaders and Presets](https://emulation.gametechwiki.com/index.php/Shaders,_presets_and_filters)
- [Libretro CRT Shader Docs](https://docs.libretro.com/shader/crt/)
- [3D Game Shaders - LUT Color Grading](https://lettier.github.io/3d-game-shaders-for-beginners/lookup-table.html)
- [Harry Alisavakis - Color Grading with LUT](https://halisavakis.com/my-take-on-shaders-color-grading-with-look-up-textures-lut/)
- [How Video Games Use LUTs](https://blog.frost.kiwi/WebGL-LUTS-made-simple/)

### Blur and Post-Processing
- [Lisyarus - Compute Shaders Gaussian Blur](https://lisyarus.github.io/blog/posts/compute-blur.html)
- [InnoGames - The Art of Blurring](https://blog.innogames.com/shader-exploration-the-art-of-blurring/)
- [Daniel Ilett - Blurring Algorithms](https://danielilett.com/2019-05-08-tut1-3-smo-blur/)
- [Ronja - Postprocessing Blur](https://www.ronja-tutorials.com/post/023-postprocessing-blur/)
- [Intel - Fast Real-Time GPU-Based Blur Algorithms](https://www.intel.com/content/www/us/en/developer/articles/technical/an-investigation-of-fast-real-time-gpu-based-image-blur-algorithms.html)
- [Bloom - Wikipedia](https://en.wikipedia.org/wiki/Bloom_(shader_effect))
- [LearnOpenGL - Bloom](https://learnopengl.com/Advanced-Lighting/Bloom)
- [The Art of Post-Processing - Wayline](https://www.wayline.io/blog/art-of-post-processing-beyond-bloom)
- [LearnOpenGL - SSAO](https://learnopengl.com/Advanced-Lighting/SSAO)
- [3D Game Shaders - SSAO](https://lettier.github.io/3d-game-shaders-for-beginners/ssao.html)
- [Catlike Coding - Depth of Field](https://catlikecoding.com/unity/tutorials/advanced-rendering/depth-of-field/)
- [Bart Wronski - Bokeh DoF](https://bartwronski.com/2014/04/07/bokeh-depth-of-field-going-insane-part-1/)

### Volumetric / God Rays
- [Volumetric Lighting - Wikipedia](https://en.wikipedia.org/wiki/Volumetric_lighting)
- [GLSL Godrays (GitHub)](https://github.com/Erkaman/glsl-godrays)
- [Screen Space God Rays - Symmetry Break](https://symmetrybreak.com/en/2024/03/01/screen-space-god-rays/)
- [Kodeco - Volumetric Light Scattering in URP](https://www.kodeco.com/22027819-volumetric-light-scattering-as-a-custom-renderer-feature-in-urp)

### 2D Lighting
- [GameMaker - Using Normal Maps for 2D Lighting](https://gamemaker.io/en/blog/using-normal-maps-to-light-your-2d-game)
- [GDQuest - Lighting with 2D Normal Maps in Godot](https://www.gdquest.com/tutorial/godot/2d/lighting-with-normal-maps/)
- [Matt Greer - Dynamic 2D Lighting and Shadows](https://www.mattgreer.dev/blog/dynamic-lighting-and-shadows/)
- [LWJGL Basics - 2D Lighting Shader](https://github.com/mattdesl/lwjgl-basics/wiki/ShaderLesson6)
- [SpriteIlluminator - Normal Map Editor](https://www.codeandweb.com/spriteilluminator)

### Particle Systems
- [Gamedeveloper - Building an Advanced Particle System](https://www.gamedeveloper.com/programming/building-an-advanced-particle-system)
- [Build New Games - Particle Systems from the Ground Up](http://buildnewgames.com/particle-systems/)
- [Wicked Engine - GPU-Based Particle Simulation](https://wickedengine.net/2017/11/gpu-based-particle-simulation/)
- [Mike Turitzin - Rendering Particles with Compute Shaders](https://miketuritzin.com/post/rendering-particles-with-compute-shaders/)
- [Data-Oriented Particle Design (Medium)](https://medium.com/low-level/data-oriented-design-journey-to-1-000-000-particles-part-1-introduction-90fe6755a32c)
- [Game Particle Effects Complete VFX Guide 2025](https://generalistprogrammer.com/tutorials/game-particle-effects-complete-vfx-programming-guide-2025)
- [Daydreamsoft - Creating Particle Systems for Special Effects](https://www.daydreamsoft.com/blog/creating-particle-systems-for-special-effects-in-games-a-beginner-to-advanced-guide)

### Screen Effects / Juice
- [Antonio Delgado - Juice It: Camera Shake](https://gt3000.medium.com/juice-it-adding-camera-shake-to-your-game-e63e1a16f0a6)
- [GameMaker - Juicy Screenshake Tutorial](https://gamemaker.io/en/tutorials/coffee-break-tutorials-juicy-screenshake-gml)
- [Dave Tech - Analysis of Screenshake Types](http://www.davetech.co.uk/gamedevscreenshake)
- [GameDev Academy - How to Improve Game Feel](https://gamedevacademy.org/game-feel-tutorial/)
- [Gamedeveloper - Slow-Mo Tips and Tricks](https://www.gamedeveloper.com/design/slow-mo-tips-and-tricks)
- [Ahmad Mohammadnejad - A More Realistic HitStop](https://www.ahmadmohammadnejad.com/sandbox/a-more-realistic-hitstop)

### Optimization
- [Unity Manual - Optimize Shaders](https://docs.unity3d.com/Manual/SL-ShaderPerformance.html)
- [NVIDIA - Shader Execution Reordering](https://developer.nvidia.com/blog/improve-shader-performance-and-in-game-frame-rates-with-shader-execution-reordering/)
- [Intel - Optimize Shaders](https://www.intel.com/content/www/us/en/docs/gpa/user-guide/2023-2/optimize-shaders.html)
- [GPU Optimization for GameDev (GitHub Gist)](https://gist.github.com/silvesthu/505cf0cbf284bb4b971f6834b8fec93d)
- [Unity Manual - Mobile Optimizations](https://docs.unity3d.com/2017.1/Documentation/Manual/MobileOptimisation.html)
- [Robot Invader - Mobile Performance Optimization](https://robotinvader.com/blog/?p=438)
- [Android Developers - Optimize with Reduced Precision](https://developer.android.com/games/optimize/vulkan-reduced-precision)

### Noise
- [The Book of Shaders - Noise](https://thebookofshaders.com/11/)
- [NVIDIA GPU Gems 2 - Improved Perlin Noise](https://developer.nvidia.com/gpugems/gpugems2/part-iii-high-quality-rendering/chapter-26-implementing-improved-perlin-noise)
- [Daniel Pokladek - Toon Water with Perlin Noise](https://danielpokladek.wordpress.com/2020/03/24/toon-water-shader-perlin-noise-animation-foam/)

### Learning Resources
- [The Book of Shaders](https://thebookofshaders.com/)
- [Shadertoy](https://shadertoy.com/)
- [Shader-Learn](https://www.shader-learn.com/)
- [Freya Holmer - Math for Game Devs / Shaders for Game Devs](https://www.classcentral.com/institution/freya-holmer)
- [Shaders for Game Devs Workbook (GitHub)](https://github.com/nucleartide/Shaders-for-Game-Devs-Workbook)
- [Acerola (Patreon)](https://www.patreon.com/acerola_t)
- [AcerolaFX (GitHub)](https://github.com/GarrettGunnell/AcerolaFX)
- [Ben Cloward Resources](https://www.bencloward.com/resources.shtml)
- [Inspirnathan - Shadertoy Tutorial Series](https://inspirnathan.com/posts/47-shadertoy-tutorial-part-1/)
- [Godot VisualShaders Docs](https://docs.godotengine.org/en/stable/tutorials/shaders/visual_shaders.html)
- [Unity Shader Graph Introduction](https://learn.unity.com/tutorial/introduction-to-shader-graph)
- [Daniel Ilett - Making Effects with Godot Visual Shaders](https://danielilett.com/2024-02-06-tut8-1-godot-shader-intro/)
