# Game Dev Research: Math & Algorithms

**Agent:** game-math-research
**Date:** 2026-03-21
**Series:** Game Development Research #12
**Scope:** Linear algebra, collision math, pathfinding, ECS, spatial partitioning, procedural generation algorithms
**Sources:** 23 web searches, 34 cited URLs (see Sources section)

---

## Table of Contents

1. [Essential Math](#1-essential-math)
   - [Vectors](#11-vectors-2d3d)
   - [Matrices](#12-matrices)
   - [Trigonometry](#13-trigonometry)
   - [Quaternions](#14-quaternions)
   - [Interpolation](#15-interpolation)
   - [Fixed-Point Math](#16-fixed-point-math)
2. [Core Algorithms](#2-core-algorithms)
   - [Collision Detection](#21-collision-detection)
   - [Spatial Partitioning](#22-spatial-partitioning)
   - [Pathfinding](#23-pathfinding)
   - [Raycasting](#24-raycasting)
   - [Rendering Sort](#25-rendering-sort)
3. [Architecture Patterns](#3-architecture-patterns)
   - [ECS](#31-entity-component-system-ecs)
   - [Game Object vs ECS vs Component](#32-game-object-vs-ecs-vs-component-based)
   - [Event Systems](#33-event-systems)
   - [Object Pooling](#34-object-pooling)
   - [State Machines](#35-state-machines)
   - [Command Pattern](#36-command-pattern)
4. [Procedural Generation Math](#4-procedural-generation-math)
   - [Noise Functions](#41-noise-functions)
   - [Wave Function Collapse](#42-wave-function-collapse)
   - [L-Systems](#43-l-systems)
   - [Poisson Disk Sampling](#44-poisson-disk-sampling)
   - [Cellular Automata](#45-cellular-automata)
   - [Marching Squares/Cubes](#46-marching-squarescubes)
5. [Randomness in Games](#5-randomness-in-games)
6. [Learning Priority by Game Type](#6-learning-priority-by-game-type)
7. [Essential Resources](#7-essential-resources)
8. [Key Takeaways](#8-key-takeaways)

---

## 1. Essential Math

### 1.1 Vectors (2D/3D)

Vectors are the foundational data type in game math. A vector represents a direction and magnitude -- used for positions, velocities, forces, normals, and nearly everything spatial.

#### Representation

```
// 2D vector
struct Vec2 {
    x: float
    y: float
}

// 3D vector
struct Vec3 {
    x: float
    y: float
    z: float
}
```

#### Core Operations

**Addition / Subtraction** -- Combines two vectors component-wise. Adding velocity to position moves an entity. Subtracting two positions yields the displacement vector between them.

```
function vec_add(a, b):
    return Vec2(a.x + b.x, a.y + b.y)

function vec_sub(a, b):
    return Vec2(a.x - b.x, a.y - b.y)

// Usage: position += velocity * delta_time
player.pos = vec_add(player.pos, vec_scale(player.vel, dt))
```

**Scalar Multiplication** -- Scales magnitude without changing direction. Used for speed, force intensity, delta_time scaling.

```
function vec_scale(v, s):
    return Vec2(v.x * s, v.y * s)
```

**Magnitude (Length)** -- Distance from origin. Used for distance checks, speed calculations.

```
function vec_length(v):
    return sqrt(v.x * v.x + v.y * v.y)

// Optimization: use length_squared to avoid sqrt when comparing distances
function vec_length_sq(v):
    return v.x * v.x + v.y * v.y

// "Is enemy within range?" -- compare squared distances
if vec_length_sq(vec_sub(enemy.pos, player.pos)) < range * range:
    attack()
```

**Normalize** -- Unit vector (length = 1) preserving direction. Critical for consistent movement speed regardless of direction.

```
function vec_normalize(v):
    len = vec_length(v)
    if len == 0:
        return Vec2(0, 0)  // guard against division by zero
    return Vec2(v.x / len, v.y / len)

// Usage: move at constant speed in any direction
direction = vec_normalize(vec_sub(target.pos, player.pos))
player.pos += vec_scale(direction, speed * dt)
```

**Dot Product** -- Scalar result encoding angular relationship. Returns `|a| * |b| * cos(theta)`. Positive = same direction, zero = perpendicular, negative = opposing.

```
function vec_dot(a, b):
    return a.x * b.x + a.y * b.y  // + a.z * b.z for 3D

// Angle between two vectors
function angle_between(a, b):
    return acos(vec_dot(vec_normalize(a), vec_normalize(b)))

// "Is target in front of player?" (field of view check)
to_target = vec_normalize(vec_sub(target.pos, player.pos))
facing = vec_normalize(player.forward)
if vec_dot(facing, to_target) > cos(fov_half_angle):
    target_is_visible = true
```

**Cross Product (3D)** -- Returns a vector perpendicular to both inputs. Magnitude = `|a| * |b| * sin(theta)`. Essential for surface normals, determining winding order.

```
function vec3_cross(a, b):
    return Vec3(
        a.y * b.z - a.z * b.y,
        a.z * b.x - a.x * b.z,
        a.x * b.y - a.y * b.x
    )

// Surface normal from triangle vertices
function triangle_normal(v0, v1, v2):
    edge1 = vec_sub(v1, v0)
    edge2 = vec_sub(v2, v0)
    return vec_normalize(vec3_cross(edge1, edge2))
```

**2D Cross Product (Perp Dot)** -- In 2D, the "cross product" yields a scalar. Useful for determining left/right side, winding order.

```
function vec2_cross(a, b):
    return a.x * b.y - a.y * b.x

// Positive = b is counterclockwise from a
// Negative = b is clockwise from a
// Zero = collinear
```

**Projection** -- Projects vector `a` onto vector `b`. Used for sliding along walls, shadow casting, physics responses.

```
function vec_project(a, b):
    // Project a onto b
    b_norm = vec_normalize(b)
    scalar = vec_dot(a, b_norm)
    return vec_scale(b_norm, scalar)

// Rejection: component of a perpendicular to b
function vec_reject(a, b):
    return vec_sub(a, vec_project(a, b))
```

**Reflection** -- Reflects vector off a surface defined by a normal. Used for bouncing projectiles, light rays.

```
function vec_reflect(incident, normal):
    // normal must be normalized
    return vec_sub(incident, vec_scale(normal, 2.0 * vec_dot(incident, normal)))
```

#### Practical Pattern: Steering Behaviors

```
// Seek: steer toward target
function seek(entity, target_pos):
    desired = vec_normalize(vec_sub(target_pos, entity.pos))
    desired = vec_scale(desired, entity.max_speed)
    steering = vec_sub(desired, entity.velocity)
    return vec_clamp(steering, entity.max_force)

// Flee: steer away from target
function flee(entity, threat_pos):
    return vec_scale(seek(entity, threat_pos), -1)
```

---

### 1.2 Matrices

Matrices encode transformations -- translation, rotation, scaling -- and can be composed by multiplication. The GPU pipeline is built on matrix math.

#### Transformation Matrices (2D, using 3x3 homogeneous coordinates)

```
// Identity (no transformation)
| 1  0  0 |
| 0  1  0 |
| 0  0  1 |

// Translation by (tx, ty)
| 1  0  tx |
| 0  1  ty |
| 0  0  1  |

// Scale by (sx, sy)
| sx  0  0 |
| 0  sy  0 |
| 0   0  1 |

// Rotation by angle theta (counterclockwise)
| cos(theta)  -sin(theta)  0 |
| sin(theta)   cos(theta)  0 |
| 0            0            1 |
```

#### 3D Transformation Matrices (4x4 homogeneous)

```
// Translation
| 1  0  0  tx |
| 0  1  0  ty |
| 0  0  1  tz |
| 0  0  0  1  |

// Scale
| sx  0   0   0 |
| 0   sy  0   0 |
| 0   0   sz  0 |
| 0   0   0   1 |

// Rotation around Z axis
| cos(theta)  -sin(theta)  0  0 |
| sin(theta)   cos(theta)  0  0 |
| 0            0            1  0 |
| 0            0            0  1 |
```

#### MVP Pipeline (Model-View-Projection)

The MVP pipeline transforms vertices from local object space to screen pixels. Three matrices, multiplied right-to-left:

```
screen_pos = Projection * View * Model * local_pos

// Model matrix: object space -> world space
//   Encodes the object's position, rotation, scale in the world
model = translate(obj.pos) * rotate(obj.rotation) * scale(obj.scale)

// View matrix: world space -> camera space
//   Inverse of the camera's model matrix
view = inverse(camera_transform)
//   Or built with lookAt:
view = lookAt(camera_pos, target_pos, up_vector)

// Projection matrix: camera space -> clip space
//   Perspective (3D with depth foreshortening):
proj = perspective(fov_y, aspect_ratio, near, far)
//   Orthographic (2D or isometric):
proj = ortho(left, right, bottom, top, near, far)
```

**Why order matters:** Matrix multiplication is not commutative. `Translate * Rotate` orbits around the origin; `Rotate * Translate` rotates in place then moves. This is a common source of bugs.

#### Matrix Multiplication

```
function mat4_multiply(A, B):
    result = Mat4()
    for row in 0..3:
        for col in 0..3:
            sum = 0
            for k in 0..3:
                sum += A[row][k] * B[k][col]
            result[row][col] = sum
    return result
```

#### Inverse Matrix

Needed for unprojecting screen coordinates back to world space (raycasting from mouse clicks), camera view matrix, and normal matrix calculation. For a pure rotation matrix, the inverse equals the transpose (much cheaper to compute).

```
// For TRS matrices (translate, rotate, uniform scale):
// inverse(S * R * T) = T_inv * R_transpose * S_inv
// General inverse: use Cramer's rule or LU decomposition
// Most engines provide mat4.inverse() -- don't hand-roll in production
```

---

### 1.3 Trigonometry

Sine and cosine drive circular and oscillatory motion. They appear constantly in 2D games.

#### Circular Motion and Aiming

```
// Position on a circle of radius r at angle theta
x = center_x + r * cos(theta)
y = center_y + r * sin(theta)

// Orbiting enemy around a point
function update_orbit(entity, center, radius, speed, dt):
    entity.angle += speed * dt
    entity.pos.x = center.x + radius * cos(entity.angle)
    entity.pos.y = center.y + radius * sin(entity.angle)

// Angle from one point to another (for aiming)
function angle_to(from, to):
    return atan2(to.y - from.y, to.x - from.x)

// Direction vector from angle
function angle_to_vec(angle):
    return Vec2(cos(angle), sin(angle))
```

#### atan2 -- The Essential Function

`atan2(y, x)` returns the angle in radians from the positive x-axis to the point (x, y), handling all four quadrants correctly. Unlike `atan(y/x)`, it never divides by zero and always returns the correct quadrant. Range: `[-pi, pi]`.

```
// Rotate turret toward mouse
turret_angle = atan2(mouse.y - turret.y, mouse.x - turret.x)
```

#### Oscillation (Bobbing, Pulsing, Waves)

```
// Bobbing item pickup (sinusoidal hover)
function update_bob(entity, time):
    entity.pos.y = entity.base_y + amplitude * sin(time * frequency)

// Pulsing glow (using sin mapped to 0..1 range)
glow_intensity = 0.5 + 0.5 * sin(time * pulse_speed)

// Wave pattern (for water, flags, etc.)
function wave_offset(x, time):
    return amplitude * sin(x * wave_number - time * speed)
```

#### Useful Identities

```
sin^2(theta) + cos^2(theta) = 1                          // Pythagorean identity
sin(a + b) = sin(a)cos(b) + cos(a)sin(b)                 // Angle addition
cos(a + b) = cos(a)cos(b) - sin(a)sin(b)
sin(2*theta) = 2 * sin(theta) * cos(theta)               // Double angle (projectile range)
```

---

### 1.4 Quaternions

Quaternions represent 3D rotations without gimbal lock. A quaternion `q = (w, x, y, z)` where `w` is the scalar part and `(x, y, z)` is the vector part. Normalized quaternions (`|q| = 1`) represent rotations.

#### Why Quaternions Over Euler Angles

| Property | Euler Angles | Quaternions |
|---|---|---|
| Gimbal lock | Yes (loses DOF at +/-90 deg) | No |
| Interpolation | Artifacts | Smooth (slerp) |
| Composition | Complex | Simple multiplication |
| Storage | 3 floats | 4 floats |
| Intuitive | Yes | No |
| GPU-friendly | Convert to matrix | Convert to matrix |

**Gimbal lock** occurs when two rotation axes align, collapsing 3 degrees of freedom to 2. At pitch = +/-90 deg, yaw and roll become indistinguishable. Quaternions avoid this by representing rotation as an axis + angle in a single algebraic structure.

**Unity golden rule:** "Read Euler angles, but always code using Quaternions."

#### Core Operations

```
// Create quaternion from axis + angle
function quat_from_axis_angle(axis, angle):
    half = angle / 2
    s = sin(half)
    return Quat(cos(half), axis.x * s, axis.y * s, axis.z * s)

// Multiply quaternions (compose rotations)
// q1 * q2 applies q2 first, then q1
function quat_multiply(q1, q2):
    return Quat(
        w = q1.w*q2.w - q1.x*q2.x - q1.y*q2.y - q1.z*q2.z,
        x = q1.w*q2.x + q1.x*q2.w + q1.y*q2.z - q1.z*q2.y,
        y = q1.w*q2.y - q1.x*q2.z + q1.y*q2.w + q1.z*q2.x,
        z = q1.w*q2.z + q1.x*q2.y - q1.y*q2.x + q1.z*q2.w
    )

// Rotate a vector by quaternion
function quat_rotate_vec(q, v):
    // q * v * q_conjugate (treating v as pure quaternion (0, vx, vy, vz))
    qv = Quat(0, v.x, v.y, v.z)
    q_conj = Quat(q.w, -q.x, -q.y, -q.z)
    result = quat_multiply(quat_multiply(q, qv), q_conj)
    return Vec3(result.x, result.y, result.z)

// Conjugate (inverse for unit quaternions)
function quat_conjugate(q):
    return Quat(q.w, -q.x, -q.y, -q.z)

// Convert to rotation matrix (for GPU upload)
function quat_to_mat3(q):
    xx = q.x * q.x; yy = q.y * q.y; zz = q.z * q.z
    xy = q.x * q.y; xz = q.x * q.z; yz = q.y * q.z
    wx = q.w * q.x; wy = q.w * q.y; wz = q.w * q.z
    return Mat3(
        1-2*(yy+zz),  2*(xy-wz),    2*(xz+wy),
        2*(xy+wz),    1-2*(xx+zz),  2*(yz-wx),
        2*(xz-wy),    2*(yz+wx),    1-2*(xx+yy)
    )
```

#### SLERP (Spherical Linear Interpolation)

Smoothly interpolates between two rotations along the shortest arc on the 4D unit sphere. Produces constant angular velocity -- critical for smooth camera and animation blending.

```
function quat_slerp(q1, q2, t):
    // t ranges from 0 (= q1) to 1 (= q2)
    dot = q1.w*q2.w + q1.x*q2.x + q1.y*q2.y + q1.z*q2.z

    // Ensure shortest path (flip q2 if dot < 0)
    if dot < 0:
        q2 = Quat(-q2.w, -q2.x, -q2.y, -q2.z)
        dot = -dot

    // If very close, fall back to lerp to avoid division by zero
    if dot > 0.9995:
        result = quat_lerp(q1, q2, t)
        return quat_normalize(result)

    theta = acos(dot)
    sin_theta = sin(theta)
    w1 = sin((1 - t) * theta) / sin_theta
    w2 = sin(t * theta) / sin_theta

    return Quat(
        w1*q1.w + w2*q2.w,
        w1*q1.x + w2*q2.x,
        w1*q1.y + w2*q2.y,
        w1*q1.z + w2*q2.z
    )
```

**SLERP formula (compact):** `slerp(q0, q1, t) = q0 * sin((1-t)*theta)/sin(theta) + q1 * sin(t*theta)/sin(theta)` where `theta = arccos(q0 . q1)`.

---

### 1.5 Interpolation

Interpolation smoothly transitions between values. The backbone of animation, camera movement, UI transitions, and procedural generation.

#### Linear Interpolation (Lerp)

```
function lerp(a, b, t):
    return a + (b - a) * t    // t in [0, 1]
    // Equivalent: a * (1 - t) + b * t

// Frame-rate independent lerp (exponential decay toward target)
// "Move 90% of the remaining distance each second"
function lerp_smooth(current, target, decay_rate, dt):
    return target + (current - target) * exp(-decay_rate * dt)

// WARNING: naive lerp in update loop is frame-rate dependent!
// BAD:  pos = lerp(pos, target, 0.1)         // faster at higher FPS
// GOOD: pos = lerp(pos, target, 1 - exp(-speed * dt))
```

#### Smoothstep and Ease Functions

```
// Smoothstep: smooth S-curve, zero derivative at 0 and 1
function smoothstep(t):
    t = clamp(t, 0, 1)
    return t * t * (3 - 2 * t)

// Smootherstep (Ken Perlin): second derivative also zero at endpoints
function smootherstep(t):
    t = clamp(t, 0, 1)
    return t * t * t * (t * (t * 6 - 15) + 10)

// Common easing functions (Robert Penner style)
function ease_in_quad(t):      return t * t
function ease_out_quad(t):     return 1 - (1 - t) * (1 - t)
function ease_in_out_quad(t):
    if t < 0.5:
        return 2 * t * t
    else:
        return 1 - pow(-2 * t + 2, 2) / 2

function ease_in_cubic(t):     return t * t * t
function ease_out_cubic(t):    return 1 - pow(1 - t, 3)
function ease_out_elastic(t):
    if t == 0 or t == 1: return t
    return pow(2, -10 * t) * sin((t * 10 - 0.75) * (2 * PI / 3)) + 1

function ease_out_bounce(t):
    if t < 1/2.75:
        return 7.5625 * t * t
    elif t < 2/2.75:
        t -= 1.5/2.75
        return 7.5625 * t * t + 0.75
    elif t < 2.5/2.75:
        t -= 2.25/2.75
        return 7.5625 * t * t + 0.9375
    else:
        t -= 2.625/2.75
        return 7.5625 * t * t + 0.984375
```

#### Bezier Curves

```
// Quadratic Bezier: 3 control points
function bezier_quadratic(p0, p1, p2, t):
    u = 1 - t
    return vec_scale(p0, u*u) + vec_scale(p1, 2*u*t) + vec_scale(p2, t*t)

// Cubic Bezier: 4 control points (used in CSS transitions, font outlines)
function bezier_cubic(p0, p1, p2, p3, t):
    u = 1 - t
    return vec_scale(p0, u*u*u) +
           vec_scale(p1, 3*u*u*t) +
           vec_scale(p2, 3*u*t*t) +
           vec_scale(p3, t*t*t)

// De Casteljau's algorithm (numerically stable, works for any degree)
function de_casteljau(points, t):
    if len(points) == 1:
        return points[0]
    new_points = []
    for i in 0..len(points)-2:
        new_points.append(lerp(points[i], points[i+1], t))
    return de_casteljau(new_points, t)
```

#### Splines

Splines connect multiple curve segments with continuity guarantees. Used for camera paths, race tracks, AI patrol routes, terrain profiles.

```
// Catmull-Rom spline: passes through all control points
// Requires 4 points: p0 (before), p1 (start), p2 (end), p3 (after)
function catmull_rom(p0, p1, p2, p3, t):
    t2 = t * t
    t3 = t2 * t
    return 0.5 * (
        (2 * p1) +
        (-p0 + p2) * t +
        (2*p0 - 5*p1 + 4*p2 - p3) * t2 +
        (-p0 + 3*p1 - 3*p2 + p3) * t3
    )

// To evaluate along the full spline:
//   Given N control points, segment i uses points [i-1, i, i+1, i+2]
//   For endpoints, duplicate the first/last point
```

---

### 1.6 Fixed-Point Math

Floating-point arithmetic is non-deterministic across platforms (different CPUs, compiler flags, instruction reordering). For lockstep multiplayer (RTS games like StarCraft, fighting games with rollback), all clients must compute identical results. Fixed-point math guarantees this.

#### Concept

A fixed-point number stores an integer scaled by a constant factor. With 16 fractional bits (Q16.16 format), the integer `65536` represents `1.0`.

```
SCALE = 65536   // 2^16 = 1.0 in fixed-point

// Convert float -> fixed
function to_fixed(f):
    return round(f * SCALE)

// Convert fixed -> float (for display only, never for game logic)
function to_float(fx):
    return fx / SCALE

// Addition/subtraction: same as integers
function fx_add(a, b): return a + b
function fx_sub(a, b): return a - b

// Multiplication: must shift back down
function fx_mul(a, b):
    return (a * b) >> 16    // or (a * b) / SCALE
    // WARNING: overflow risk with 32-bit ints if a*b > 2^31
    // Use 64-bit intermediate: return (int64(a) * int64(b)) >> 16

// Division
function fx_div(a, b):
    return (int64(a) << 16) / b

// Fixed-point sin/cos: use lookup table (1024 entries for 0..2*pi)
SIN_TABLE = [to_fixed(sin(i * 2 * PI / 1024)) for i in 0..1023]

function fx_sin(angle_fixed):
    index = (angle_fixed >> 6) & 1023   // map angle to table index
    return SIN_TABLE[index]
```

#### When to Use Fixed-Point

| Scenario | Use Fixed-Point? |
|---|---|
| Lockstep RTS multiplayer | Yes -- mandatory |
| Fighting game rollback netcode | Yes -- mandatory |
| Physics in deterministic replay | Yes |
| Single-player 2D platformer | No -- float is fine |
| 3D rendering pipeline | No -- GPU uses floats |
| Server-authoritative FPS | No -- server is authority |

**Trade-off:** Reduced range/precision vs. floats, harder to program, but absolute cross-platform determinism.

---

## 2. Core Algorithms

### 2.1 Collision Detection

Collision detection has two phases:
1. **Broad phase** -- quickly eliminate pairs that cannot collide (spatial partitioning, bounding volumes)
2. **Narrow phase** -- precise intersection tests on remaining candidates

#### AABB (Axis-Aligned Bounding Box)

The simplest and fastest test. Boxes aligned to world axes. No rotation.

```
struct AABB {
    min: Vec2   // bottom-left corner
    max: Vec2   // top-right corner
}

function aabb_overlap(a, b):
    return (a.min.x <= b.max.x and a.max.x >= b.min.x and
            a.min.y <= b.max.y and a.max.y >= b.min.y)

// 3D version adds z-axis check
function aabb_overlap_3d(a, b):
    return (a.min.x <= b.max.x and a.max.x >= b.min.x and
            a.min.y <= b.max.y and a.max.y >= b.min.y and
            a.min.z <= b.max.z and a.max.z >= b.min.z)

// AABB vs Point
function aabb_contains_point(box, point):
    return (point.x >= box.min.x and point.x <= box.max.x and
            point.y >= box.min.y and point.y <= box.max.y)
```

**Cost:** O(1) per pair -- just 4 comparisons in 2D, 6 in 3D.
**Limitation:** Poor fit for rotated or elongated shapes (large empty area in bounding box).

#### Circle/Sphere Collision

```
function circle_overlap(a_pos, a_radius, b_pos, b_radius):
    dist_sq = vec_length_sq(vec_sub(a_pos, b_pos))
    sum_radii = a_radius + b_radius
    return dist_sq <= sum_radii * sum_radii

// Penetration depth and normal (for physics response)
function circle_collision_info(a_pos, a_r, b_pos, b_r):
    diff = vec_sub(b_pos, a_pos)
    dist = vec_length(diff)
    if dist >= a_r + b_r:
        return None
    normal = vec_normalize(diff)         // direction to push apart
    penetration = (a_r + b_r) - dist     // how deep the overlap is
    return CollisionInfo(normal, penetration)
```

#### AABB vs Circle

```
function aabb_circle_overlap(box, circle_pos, circle_r):
    // Find closest point on AABB to circle center
    closest_x = clamp(circle_pos.x, box.min.x, box.max.x)
    closest_y = clamp(circle_pos.y, box.min.y, box.max.y)
    closest = Vec2(closest_x, closest_y)

    dist_sq = vec_length_sq(vec_sub(circle_pos, closest))
    return dist_sq <= circle_r * circle_r
```

#### SAT (Separating Axis Theorem)

Works for any convex polygon. If there exists an axis along which the projections of two shapes don't overlap, they don't collide. Test all potential separating axes (normals of each polygon's edges).

```
function sat_overlap(poly_a, poly_b):
    // Test axes from both polygons
    for axis in get_axes(poly_a) + get_axes(poly_b):
        proj_a = project_polygon(poly_a, axis)
        proj_b = project_polygon(poly_b, axis)
        if not projections_overlap(proj_a, proj_b):
            return false  // found separating axis -- no collision
    return true  // no separating axis found -- collision

function get_axes(polygon):
    axes = []
    for i in 0..len(polygon.vertices)-1:
        edge = vec_sub(polygon.vertices[(i+1) % len], polygon.vertices[i])
        // Normal to the edge (perpendicular)
        normal = vec_normalize(Vec2(-edge.y, edge.x))
        axes.append(normal)
    return axes

function project_polygon(polygon, axis):
    min_proj = INF
    max_proj = -INF
    for vertex in polygon.vertices:
        proj = vec_dot(vertex, axis)
        min_proj = min(min_proj, proj)
        max_proj = max(max_proj, proj)
    return (min_proj, max_proj)

function projections_overlap(a, b):
    return a[1] >= b[0] and b[1] >= a[0]
```

**Cost:** O(n + m) where n, m = number of edges on each polygon.
**Limitation:** Only works for convex shapes. Decompose concave shapes into convex parts first.
**OBB variant:** For oriented bounding boxes in 3D, test 15 axes (3 face normals per box + 9 edge cross-products). Numerically stable.

#### GJK (Gilbert-Johnson-Keerthi)

More sophisticated algorithm for convex shapes. Uses Minkowski difference -- if the Minkowski difference of two shapes contains the origin, they overlap. Iteratively builds a simplex (line, triangle, tetrahedron) in Minkowski difference space.

```
// High-level GJK (2D)
function gjk(shape_a, shape_b):
    direction = Vec2(1, 0)  // initial arbitrary direction
    simplex = []

    // Get first support point on Minkowski difference
    point = support(shape_a, shape_b, direction)
    simplex.append(point)
    direction = vec_scale(point, -1)  // toward origin

    while true:
        point = support(shape_a, shape_b, direction)

        // If new point didn't pass the origin, no collision
        if vec_dot(point, direction) < 0:
            return false

        simplex.append(point)

        // Check if simplex contains the origin
        if handle_simplex(simplex, direction):
            return true  // collision detected
        // direction is updated by handle_simplex to point toward origin

// Support function: farthest point in Minkowski difference along direction
function support(shape_a, shape_b, direction):
    far_a = shape_a.farthest_point(direction)
    far_b = shape_b.farthest_point(vec_scale(direction, -1))
    return vec_sub(far_a, far_b)
```

**Why GJK:** Works for any convex shape (not just polygons), doesn't need edge normals, naturally extends to 3D. Paired with **EPA** (Expanding Polytope Algorithm) for penetration depth. Used in Bullet Physics, Box2D.

#### Sweep and Prune (Broad Phase)

Sorts bounding box endpoints along an axis. Only pairs whose intervals overlap on the sorting axis need narrow-phase testing. Exploits frame-to-frame coherence -- the sorted list changes little between frames.

```
function sweep_and_prune(entities):
    // Sort by min.x (insertion sort exploits temporal coherence)
    sorted_list = sort(entities, key=lambda e: e.aabb.min.x)

    active = []
    pairs = []

    for entity in sorted_list:
        // Remove entities whose max.x is behind current entity's min.x
        active = [e for e in active if e.aabb.max.x >= entity.aabb.min.x]

        // All remaining active entities overlap on x-axis
        for other in active:
            // Check y-axis overlap (and z for 3D)
            if entity.aabb.min.y <= other.aabb.max.y and entity.aabb.max.y >= other.aabb.min.y:
                pairs.append((entity, other))

        active.append(entity)

    return pairs
```

**Cost:** O(n log n) initial sort, O(n) with insertion sort on subsequent frames. Far better than O(n^2) brute force for large scenes. Used in Bullet Physics (`btAxisSweep3`).

#### Swept Tests (Continuous Collision Detection)

For fast-moving objects that might tunnel through thin obstacles between frames:

```
// Swept AABB: extrude shape along velocity vector, test against static AABB
// Swept sphere: cast a ray from center, expand obstacle by sphere radius
// Time of impact (TOI): find exact t in [0, dt] where collision first occurs
```

---

### 2.2 Spatial Partitioning

Spatial data structures reduce "which objects are near X?" from O(n) to O(log n) or O(1).

#### Grid (Uniform Spatial Hash)

Divides space into fixed-size cells. Objects register in every cell they touch. Lookups are O(1).

```
struct SpatialGrid {
    cell_size: float
    cells: HashMap<(int, int), List<Entity>>
}

function grid_insert(grid, entity):
    min_cell = (floor(entity.aabb.min.x / grid.cell_size),
                floor(entity.aabb.min.y / grid.cell_size))
    max_cell = (floor(entity.aabb.max.x / grid.cell_size),
                floor(entity.aabb.max.y / grid.cell_size))
    for cx in min_cell.x..max_cell.x:
        for cy in min_cell.y..max_cell.y:
            grid.cells[(cx, cy)].append(entity)

function grid_query(grid, aabb):
    results = set()
    min_cell = (floor(aabb.min.x / grid.cell_size),
                floor(aabb.min.y / grid.cell_size))
    max_cell = (floor(aabb.max.x / grid.cell_size),
                floor(aabb.max.y / grid.cell_size))
    for cx in min_cell.x..max_cell.x:
        for cy in min_cell.y..max_cell.y:
            for entity in grid.cells.get((cx, cy), []):
                results.add(entity)
    return results
```

**Best for:** Uniformly distributed objects of similar size (bullets, particles, tile-based games).
**Cell size heuristic:** 2-4x the average entity size.

#### Quadtree (2D) / Octree (3D)

Recursively subdivides space into quadrants when a node exceeds a capacity threshold. Adapts to non-uniform distributions.

```
struct QuadTree {
    boundary: AABB
    capacity: int          // max entities before split (typically 4-16)
    entities: List<Entity>
    children: [NW, NE, SW, SE] or null
    depth: int
    max_depth: int         // prevent infinite recursion (typically 8-12)
}

function quadtree_insert(tree, entity):
    if not aabb_overlap(tree.boundary, entity.aabb):
        return false

    if tree.children == null and (len(tree.entities) < tree.capacity or tree.depth >= tree.max_depth):
        tree.entities.append(entity)
        return true

    if tree.children == null:
        subdivide(tree)  // create 4 children

    for child in tree.children:
        quadtree_insert(child, entity)
    return true

function quadtree_query(tree, range):
    results = []
    if not aabb_overlap(tree.boundary, range):
        return results

    for entity in tree.entities:
        if aabb_overlap(entity.aabb, range):
            results.append(entity)

    if tree.children != null:
        for child in tree.children:
            results.extend(quadtree_query(child, range))

    return results
```

**When quadtree beats grid:** Non-uniform distributions (clustered entities with large empty areas), variable-sized objects, dynamic scenes where density shifts.

#### BSP Tree (Binary Space Partition)

Recursively splits space with arbitrary planes (not axis-aligned). Classic use: Doom-era rendering (back-to-front ordering), CSG (Constructive Solid Geometry), and indoor visibility determination.

```
struct BSPNode {
    plane: Plane           // splitting plane (normal + distance)
    front: BSPNode or null // entities in front of plane
    back: BSPNode or null  // entities behind plane
    polygons: List         // polygons on the plane
}

// Back-to-front traversal (painter's algorithm ordering)
function bsp_traverse(node, camera_pos):
    if node == null: return

    side = plane_classify(node.plane, camera_pos)
    if side == FRONT:
        bsp_traverse(node.back, camera_pos)    // draw far side first
        draw(node.polygons)
        bsp_traverse(node.front, camera_pos)
    else:
        bsp_traverse(node.front, camera_pos)
        draw(node.polygons)
        bsp_traverse(node.back, camera_pos)
```

#### R-Tree / BVH

- **R-Tree:** B-tree for spatial data. Each node contains a bounding box enclosing all children. Used in databases (PostGIS) and for large-scale static geometry queries
- **BVH (Bounding Volume Hierarchy):** Tree of bounding volumes (AABBs or spheres). Standard for modern ray-tracers and physics engines. Fast updates for dynamic objects

#### Comparison Table

| Structure | Insert | Query | Best For |
|---|---|---|---|
| Grid | O(1) | O(1) per cell | Uniform density, similar sizes |
| Quadtree | O(log n) | O(log n + k) | Variable density, 2D |
| Octree | O(log n) | O(log n + k) | Variable density, 3D |
| BSP | O(n log n) build | O(n) traverse | Static geometry, visibility |
| R-Tree | O(log n) | O(log n + k) | Large datasets, databases |
| BVH | O(n log n) build | O(log n) | Ray tracing, physics |

**Selection heuristic:** Static geometry = BSP. Dynamic 2D = quadtree/grid. Dynamic 3D variable density = octree/BVH. Many moving objects of similar size = grid or sweep-and-prune.

---

### 2.3 Pathfinding

#### BFS (Breadth-First Search)

Unweighted grid pathfinding. Finds shortest path in terms of number of steps. Simple and correct but doesn't account for movement costs.

```
function bfs(grid, start, goal):
    queue = Queue()
    queue.enqueue(start)
    came_from = {start: null}

    while not queue.empty():
        current = queue.dequeue()
        if current == goal:
            return reconstruct_path(came_from, start, goal)

        for neighbor in grid.neighbors(current):
            if neighbor not in came_from and grid.is_walkable(neighbor):
                came_from[neighbor] = current
                queue.enqueue(neighbor)

    return null  // no path exists

function reconstruct_path(came_from, start, goal):
    path = []
    current = goal
    while current != start:
        path.append(current)
        current = came_from[current]
    path.append(start)
    path.reverse()
    return path
```

#### Dijkstra's Algorithm

Weighted graph pathfinding. Finds shortest path by total cost. BFS is a special case of Dijkstra where all edge weights are 1.

```
function dijkstra(graph, start, goal):
    open_set = PriorityQueue()
    open_set.insert(start, 0)
    came_from = {start: null}
    cost_so_far = {start: 0}

    while not open_set.empty():
        current = open_set.pop_min()

        if current == goal:
            return reconstruct_path(came_from, start, goal)

        for neighbor, edge_cost in graph.neighbors(current):
            new_cost = cost_so_far[current] + edge_cost
            if neighbor not in cost_so_far or new_cost < cost_so_far[neighbor]:
                cost_so_far[neighbor] = new_cost
                came_from[neighbor] = current
                open_set.insert(neighbor, new_cost)

    return null
```

#### A* (A-Star)

Dijkstra + heuristic. The heuristic estimates remaining distance to goal, allowing A* to explore toward the goal instead of expanding uniformly. The heuristic must be **admissible** (never overestimates) for optimality. Used in approximately 95% of game pathfinding.

```
function a_star(grid, start, goal):
    open_set = PriorityQueue()   // min-heap by f_score
    open_set.insert(start, 0)
    came_from = {start: null}
    g_score = {start: 0}        // cost from start to node
    f_score = {start: heuristic(start, goal)}  // g + h

    while not open_set.empty():
        current = open_set.pop_min()

        if current == goal:
            return reconstruct_path(came_from, start, goal)

        for neighbor, move_cost in grid.neighbors(current):
            tentative_g = g_score[current] + move_cost

            if neighbor not in g_score or tentative_g < g_score[neighbor]:
                g_score[neighbor] = tentative_g
                f = tentative_g + heuristic(neighbor, goal)
                f_score[neighbor] = f
                came_from[neighbor] = current
                open_set.insert(neighbor, f)

    return null  // no path

// Heuristic functions
function manhattan(a, b):      // 4-directional movement
    return abs(a.x - b.x) + abs(a.y - b.y)

function euclidean(a, b):      // any-angle movement
    return sqrt((a.x-b.x)^2 + (a.y-b.y)^2)

function chebyshev(a, b):      // 8-directional movement
    return max(abs(a.x - b.x), abs(a.y - b.y))

function octile(a, b):         // 8-directional, accurate
    dx = abs(a.x - b.x)
    dy = abs(a.y - b.y)
    return max(dx, dy) + (SQRT2 - 1) * min(dx, dy)
```

**Critical insight:** The choice of heuristic determines behavior:
- `h = 0` -- degenerates to Dijkstra (guaranteed optimal, explores everything)
- `h = exact distance` -- goes straight to goal (no wasted exploration)
- `h > actual` -- faster but may miss optimal path (inadmissible)
- `h >> actual` -- becomes greedy best-first (fast, often suboptimal)

#### Jump Point Search (JPS)

Optimization of A* on uniform-cost grids. Exploits grid symmetry to "jump" over intermediate nodes. Typical speedup: 10-30x over A* on open terrain.

```
// JPS key idea: instead of expanding all neighbors, jump in each direction
// until hitting a wall, the goal, or a "forced neighbor" (where path could turn)

function jps_identify_successors(node, goal, grid):
    successors = []
    neighbors = jps_prune_neighbors(node, node.parent, grid)

    for neighbor in neighbors:
        jump_point = jps_jump(neighbor, direction(node, neighbor), goal, grid)
        if jump_point != null:
            successors.append(jump_point)

    return successors

function jps_jump(pos, dir, goal, grid):
    next_pos = pos + dir
    if not grid.is_walkable(next_pos):
        return null
    if next_pos == goal:
        return next_pos
    // Check for forced neighbors
    if has_forced_neighbors(next_pos, dir, grid):
        return next_pos
    // Diagonal movement: check cardinal sub-jumps
    if dir.x != 0 and dir.y != 0:
        if jps_jump(next_pos, Vec2(dir.x, 0), goal, grid) != null:
            return next_pos
        if jps_jump(next_pos, Vec2(0, dir.y), goal, grid) != null:
            return next_pos
    return jps_jump(next_pos, dir, goal, grid)  // keep jumping
```

**Limitation:** Only works on uniform-cost grids (all tiles have the same movement cost). For weighted terrain, use A* with a weighted heuristic.

#### Flow Fields

Precompute a vector field from every cell pointing toward the goal. All agents read the field -- no per-agent pathfinding. Used in RTS games with hundreds/thousands of units (StarCraft 2).

```
function generate_flow_field(grid, goal):
    // Step 1: BFS/Dijkstra to compute cost field (distance from each cell to goal)
    cost = grid-sized 2D array, fill with INF
    cost[goal.x][goal.y] = 0
    queue = Queue()
    queue.enqueue(goal)

    while not queue.empty():
        current = queue.dequeue()
        for neighbor in grid.neighbors(current):
            if grid.is_walkable(neighbor):
                new_cost = cost[current.x][current.y] + 1
                if new_cost < cost[neighbor.x][neighbor.y]:
                    cost[neighbor.x][neighbor.y] = new_cost
                    queue.enqueue(neighbor)

    // Step 2: Generate direction vectors (each cell points to lowest-cost neighbor)
    flow = grid-sized 2D array of Vec2
    for each cell (x, y):
        best_dir = Vec2(0, 0)
        best_cost = cost[x][y]
        for neighbor in neighbors(x, y):
            if cost[neighbor.x][neighbor.y] < best_cost:
                best_cost = cost[neighbor.x][neighbor.y]
                best_dir = vec_normalize(Vec2(neighbor.x - x, neighbor.y - y))
        flow[x][y] = best_dir

    return flow

// Agent movement -- just look up the field
function move_agent(agent, flow_field, dt):
    cell = world_to_grid(agent.pos)
    direction = flow_field[cell.x][cell.y]
    agent.pos += direction * agent.speed * dt
```

**Cost:** O(n) build (n = cells), O(1) per agent per frame lookup. With 1000 agents, this crushes A*-per-agent.

#### Navigation Meshes (NavMesh)

The modern standard for 3D pathfinding. The walkable surface is decomposed into convex polygons. Pathfinding runs on the polygon graph (much smaller than a grid), then a "string-pulling" algorithm (funnel algorithm) produces a smooth path.

```
// NavMesh pathfinding pipeline:
// 1. Build navmesh from level geometry (usually offline, tool like Recast)
// 2. Find which polygon the start/goal points are in
// 3. A* on polygon adjacency graph
// 4. Funnel algorithm to smooth the path through polygon edges

// Most engines (Unity, Unreal, Godot) provide built-in NavMesh support.
// Recast/Detour (open source) is the industry standard library.
// Key parameters: agent radius, agent height, max slope, step height.
```

#### Pathfinding Comparison

| Algorithm | Graph Type | Weighted | Optimal | Best For |
|---|---|---|---|---|
| BFS | Any | No | Yes (unweighted) | Simple grids |
| Dijkstra | Any | Yes | Yes | Weighted graphs |
| A* | Any | Yes | Yes (admissible h) | Single agent, point-to-point |
| JPS | Uniform grid | No | Yes | Large open grids |
| Flow Field | Grid | Yes | Yes | Many agents, one goal |
| NavMesh | Polygon mesh | Yes | Yes | 3D environments |

---

### 2.4 Raycasting

Raycasting determines what a ray (origin + direction) hits. Used for line-of-sight, bullet trajectories, mouse picking, and rendering.

#### DDA (Digital Differential Analyzer) -- Grid Raycasting

Steps through grid cells along a ray. Used in tile-based games and was the basis for Wolfenstein 3D rendering.

```
function dda_raycast(grid, origin, direction, max_dist):
    // Which cell we're in
    cell_x = floor(origin.x)
    cell_y = floor(origin.y)

    // Direction to step in each axis
    step_x = 1 if direction.x >= 0 else -1
    step_y = 1 if direction.y >= 0 else -1

    // Distance along ray to cross one full cell in each axis
    t_delta_x = abs(1.0 / direction.x) if direction.x != 0 else INF
    t_delta_y = abs(1.0 / direction.y) if direction.y != 0 else INF

    // Distance to first cell boundary
    if direction.x >= 0:
        t_max_x = (cell_x + 1 - origin.x) * t_delta_x
    else:
        t_max_x = (origin.x - cell_x) * t_delta_x

    if direction.y >= 0:
        t_max_y = (cell_y + 1 - origin.y) * t_delta_y
    else:
        t_max_y = (origin.y - cell_y) * t_delta_y

    dist = 0
    while dist < max_dist:
        if grid.is_solid(cell_x, cell_y):
            return HitResult(cell_x, cell_y, dist)

        // Step to next cell boundary (whichever is closer)
        if t_max_x < t_max_y:
            dist = t_max_x
            t_max_x += t_delta_x
            cell_x += step_x
        else:
            dist = t_max_y
            t_max_y += t_delta_y
            cell_y += step_y

    return null  // no hit within max_dist
```

#### Bresenham's Line Algorithm

Rasterizes a line between two integer points using only integer arithmetic. Not exactly raycasting but closely related -- used for line-of-sight on grids, drawing lines on pixel displays.

```
function bresenham(x0, y0, x1, y1):
    points = []
    dx = abs(x1 - x0)
    dy = abs(y1 - y0)
    sx = 1 if x0 < x1 else -1
    sy = 1 if y0 < y1 else -1
    err = dx - dy

    while true:
        points.append((x0, y0))
        if x0 == x1 and y0 == y1:
            break
        e2 = 2 * err
        if e2 > -dy:
            err -= dy
            x0 += sx
        if e2 < dx:
            err += dx
            y0 += sy

    return points

// Line-of-sight check
function has_line_of_sight(grid, from, to):
    for (x, y) in bresenham(from.x, from.y, to.x, to.y):
        if grid.is_opaque(x, y):
            return false
    return true
```

#### Ray vs AABB (Slab Method)

```
function ray_aabb_intersect(ray_origin, ray_dir, box):
    inv_dir = Vec3(1/ray_dir.x, 1/ray_dir.y, 1/ray_dir.z)

    t1 = (box.min.x - ray_origin.x) * inv_dir.x
    t2 = (box.max.x - ray_origin.x) * inv_dir.x
    t3 = (box.min.y - ray_origin.y) * inv_dir.y
    t4 = (box.max.y - ray_origin.y) * inv_dir.y

    tmin = max(min(t1, t2), min(t3, t4))
    tmax = min(max(t1, t2), max(t3, t4))

    // 3D: add z-axis slab
    // t5 = (box.min.z - ray_origin.z) * inv_dir.z
    // t6 = (box.max.z - ray_origin.z) * inv_dir.z
    // tmin = max(tmin, min(t5, t6))
    // tmax = min(tmax, max(t5, t6))

    if tmax < 0 or tmin > tmax:
        return null  // no intersection
    return tmin if tmin >= 0 else tmax  // return distance
```

---

### 2.5 Rendering Sort

#### Z-Buffer (Depth Buffer)

The modern standard. Each pixel stores its depth. When rendering a fragment, compare its depth against the buffer -- only write if closer. Handles arbitrary overlap without sorting.

```
// Conceptual z-buffer (GPU does this in hardware)
depth_buffer = 2D array of float, initialized to FAR_PLANE

function render_fragment(x, y, depth, color):
    if depth < depth_buffer[x][y]:
        depth_buffer[x][y] = depth
        color_buffer[x][y] = color
```

**Transparency problem:** Z-buffer doesn't handle semi-transparent surfaces. Transparent objects must be sorted back-to-front and drawn after all opaque geometry (with depth writes disabled). This is why transparency remains one of the hardest problems in real-time rendering.

#### Painter's Algorithm

Draw back-to-front. Later draws overwrite earlier ones. Used in 2D games (sprite layering) and for transparent 3D objects.

```
function painters_sort(drawables, camera_pos):
    // Sort by distance from camera (farthest first)
    drawables.sort(key=lambda d: -distance(d.pos, camera_pos))
    for drawable in drawables:
        draw(drawable)
```

**Limitation:** Fails for overlapping/intersecting geometry (cyclic occlusion). BSP trees solve this for static geometry.

#### 2D Sprite Sort (Isometric / Top-Down)

```
// Isometric sort: higher y = drawn later (appears in front)
sprites.sort(key=lambda s: s.y + s.z * 0.01)

// More robust: sort by (layer, y_bottom, x)
sprites.sort(key=lambda s: (s.layer, s.y + s.height, s.x))
```

---

## 3. Architecture Patterns

### 3.1 Entity-Component-System (ECS)

ECS separates data (components) from behavior (systems) and identity (entities). Driven by data-oriented design principles -- optimizing for how CPUs actually access memory.

#### Core Concepts

- **Entity:** A unique ID (integer). No data, no behavior. Just an index into component arrays.
- **Component:** Pure data. No methods. `Position { x, y }`, `Velocity { dx, dy }`, `Health { current, max }`.
- **System:** Logic operating on entities that have a specific set of components. Iterates over matching entities each frame.

```
// Components -- pure data structs
struct Position { x: float, y: float }
struct Velocity { dx: float, dy: float }
struct Sprite { texture_id: int, width: int, height: int }
struct Health { current: int, max: int }
struct Enemy { }   // tag component -- no data, just marks an entity

// Systems -- functions that operate on component queries
function movement_system(world, dt):
    for entity, (pos, vel) in world.query(Position, Velocity):
        pos.x += vel.dx * dt
        pos.y += vel.dy * dt

function render_system(world, renderer):
    for entity, (pos, sprite) in world.query(Position, Sprite):
        renderer.draw(sprite.texture_id, pos.x, pos.y)

function damage_system(world):
    for entity, (health,) in world.query(Health):
        if health.current <= 0:
            world.destroy(entity)
```

#### Why ECS -- Cache Friendliness

Traditional OOP stores each object's data together in memory: `[Object1: pos, vel, sprite, health, ai, ...] [Object2: pos, vel, sprite, health, ai, ...]`. When the movement system only needs `pos` and `vel`, it loads entire objects into cache -- wasting bandwidth on `sprite`, `health`, `ai`.

ECS stores each component type in a contiguous array: `[pos1, pos2, pos3, ...] [vel1, vel2, vel3, ...]`. The movement system iterates over tightly packed `Position` and `Velocity` arrays -- perfect L1/L2 cache utilization. This can yield 10-100x performance improvements for systems processing thousands of entities.

```
// Struct of Arrays (SoA) -- ECS layout
positions:  [pos1, pos2, pos3, pos4, ...]   // contiguous in memory
velocities: [vel1, vel2, vel3, vel4, ...]   // contiguous in memory

// Array of Structs (AoS) -- traditional OOP layout
objects: [
    {pos1, vel1, sprite1, health1, ...},    // scattered fields
    {pos2, vel2, sprite2, health2, ...},    // cache miss on irrelevant fields
]
```

**Performance:** Unity DOTS reports 50-100x improvements for CPU-bound workloads vs. MonoBehaviour.

#### Archetypes (Modern ECS Pattern)

Used by Bevy (Rust) and Unity DOTS. Entities with the same component set are grouped into "archetypes." Each archetype stores its components in contiguous arrays. Adding/removing a component moves the entity to a different archetype.

```
// Archetype: (Position, Velocity, Sprite) -- moving sprites
// Memory: [pos1, pos2, pos3] [vel1, vel2, vel3] [spr1, spr2, spr3]

// Archetype: (Position, Velocity, Sprite, Enemy) -- moving enemy sprites
// Memory: [pos4, pos5] [vel4, vel5] [spr4, spr5] [enemy4, enemy5]

// Query for (Position, Velocity): iterates both archetypes
// Query for (Position, Velocity, Enemy): only the second archetype
```

#### Bevy ECS Example (Rust)

```rust
// Components
#[derive(Component)]
struct Position { x: f32, y: f32 }

#[derive(Component)]
struct Velocity { dx: f32, dy: f32 }

// System
fn movement_system(mut query: Query<(&mut Position, &Velocity)>, time: Res<Time>) {
    for (mut pos, vel) in &mut query {
        pos.x += vel.dx * time.delta_secs();
        pos.y += vel.dy * time.delta_secs();
    }
}

// App setup
fn main() {
    App::new()
        .add_plugins(DefaultPlugins)
        .add_systems(Update, movement_system)
        .run();
}
```

#### Unity DOTS Example (C#)

```csharp
// Component (IComponentData = unmanaged, blittable data)
public struct Position : IComponentData { public float3 Value; }
public struct Velocity : IComponentData { public float3 Value; }

// System (ISystem for Burst-compiled performance)
[BurstCompile]
public partial struct MovementSystem : ISystem {
    [BurstCompile]
    public void OnUpdate(ref SystemState state) {
        float dt = SystemAPI.Time.DeltaTime;
        foreach (var (pos, vel) in SystemAPI.Query<RefRW<Position>, RefRO<Velocity>>()) {
            pos.ValueRW.Value += vel.ValueRO.Value * dt;
        }
    }
}
```

#### Major ECS Implementations

| Framework | Language | Notes |
|-----------|----------|-------|
| Unity DOTS/Entities | C# | Production-ready, Burst compiler for SIMD |
| Bevy | Rust | ECS-first, excellent ergonomics |
| Flecs | C/C++ | High-performance, production games |
| Unreal Mass Entity | C++ | Crowd simulation, large-scale AI |
| EnTT | C++ | Header-only, sparse-set based |

---

### 3.2 Game Object vs ECS vs Component-Based

| Pattern | Data Location | Behavior Location | Flexibility | Performance |
|---|---|---|---|---|
| **Inheritance** (GameObject) | In class | In class methods | Low (deep hierarchies) | Moderate |
| **Component-Based** (Unity MonoBehaviour) | In components | In components | High | Moderate |
| **ECS** | In components (pure data) | In systems (separate) | Very high | Very high |

**Inheritance problem:** The classic diamond: `FlyingEnemy` inherits from both `Flying` and `Enemy` which both inherit from `GameObject`. Deep inheritance trees become rigid and require refactoring when requirements change.

**Component-based:** Unity's MonoBehaviour approach -- components have both data and behavior. Flexible composition but methods scattered across components. Each component is a separate heap allocation with its own update loop.

**ECS:** Maximum separation. Components are dumb data. Systems are pure functions. Entities are just IDs. The most flexible and performant but the hardest mental model shift from OOP.

**Recommendation:** Use ECS for systems with many similar entities (bullets, particles, AI agents, terrain chunks). Use component-based for unique game objects (player, UI, cutscene controllers). Most real games mix both.

---

### 3.3 Event Systems

Decouple producers from consumers. When something happens (damage dealt, item picked up, door opened), publish an event. Any number of systems can subscribe.

```
struct EventBus {
    listeners: HashMap<EventType, List<Callback>>
}

function emit(bus, event_type, data):
    for callback in bus.listeners.get(event_type, []):
        callback(data)

function subscribe(bus, event_type, callback):
    bus.listeners[event_type].append(callback)

// Usage
bus.subscribe(EventType.DAMAGE_DEALT, update_health_bar)
bus.subscribe(EventType.DAMAGE_DEALT, play_hit_sound)
bus.subscribe(EventType.DAMAGE_DEALT, spawn_particles)
bus.emit(EventType.DAMAGE_DEALT, {target: enemy, amount: 25})
```

**Queued events vs immediate dispatch:** Immediate dispatch calls handlers synchronously (simpler, but can cause re-entrancy bugs). Queued events buffer events and process them at a defined point in the frame (safer, easier to debug, allows event batching).

```
// Queued event system
struct QueuedEventBus {
    listeners: HashMap<EventType, List<Callback>>
    queue: List<(EventType, Data)>
}

function emit(bus, event_type, data):
    bus.queue.append((event_type, data))

function process(bus):
    while bus.queue not empty:
        event_type, data = bus.queue.pop_front()
        for callback in bus.listeners.get(event_type, []):
            callback(data)
    // NOTE: handlers can emit new events -- those are processed
    // in the same frame. Guard against infinite loops.
```

**Risk:** Subscription lifecycle -- store callback refs on `self`, unsubscribe in `shutdown()`. Memory leaks from forgotten subscriptions are a classic bug.

---

### 3.4 Object Pooling

Reuse objects instead of allocating/deallocating. Critical for bullets, particles, sound effects -- anything created and destroyed frequently. Avoids GC spikes (C#/Java), heap fragmentation (C/C++), and allocation overhead.

```
struct ObjectPool<T> {
    available: Stack<T>     // ready-to-use objects
    active: Set<T>          // currently in use
    factory: () -> T        // creates new objects if pool is empty
    max_size: int
}

function pool_get(pool):
    if pool.available.is_empty():
        if pool.active.size() < pool.max_size:
            obj = pool.factory()
        else:
            return null  // pool exhausted
    else:
        obj = pool.available.pop()
    obj.reset()             // reinitialize to clean state
    pool.active.add(obj)
    return obj

function pool_return(pool, obj):
    obj.deactivate()        // hide, stop updating
    pool.active.remove(obj)
    pool.available.push(obj)

// Usage: bullet pool
bullet_pool = ObjectPool(factory=create_bullet, max_size=500)

function fire_weapon():
    bullet = pool_get(bullet_pool)
    if bullet:
        bullet.pos = gun.muzzle_pos
        bullet.vel = gun.direction * bullet_speed

function on_bullet_hit(bullet):
    spawn_impact_effect(bullet.pos)
    pool_return(bullet_pool, bullet)
```

**Pre-warming:** Allocate objects at load time, not during gameplay. `for i in 0..pool_size: pool.available.push(factory())`.

---

### 3.5 State Machines

#### Finite State Machine (FSM)

Each entity has exactly one active state. States define behavior; transitions define valid state changes.

```
enum EnemyState { IDLE, PATROL, CHASE, ATTACK, DEAD }

struct FSM {
    current_state: State
    transitions: HashMap<(State, Trigger), State>
}

function fsm_update(fsm, entity, dt):
    match fsm.current_state:
        IDLE:
            if can_see_player(entity):
                fsm_transition(fsm, entity, CHASE)
            elif patrol_timer_expired(entity):
                fsm_transition(fsm, entity, PATROL)
        PATROL:
            move_along_path(entity, dt)
            if can_see_player(entity):
                fsm_transition(fsm, entity, CHASE)
        CHASE:
            move_toward_player(entity, dt)
            if in_attack_range(entity):
                fsm_transition(fsm, entity, ATTACK)
            elif lost_sight_of_player(entity):
                fsm_transition(fsm, entity, PATROL)
        ATTACK:
            perform_attack(entity, dt)
            if attack_finished(entity):
                fsm_transition(fsm, entity, CHASE)
        DEAD:
            // no updates

function fsm_transition(fsm, entity, new_state):
    fsm.current_state.on_exit(entity)
    fsm.current_state = new_state
    fsm.current_state.on_enter(entity)
```

#### Pushdown Automaton (Stack-Based FSM)

FSM with a state stack. `push` a new state to temporarily override behavior; `pop` to return to previous. Used for interrupts: an enemy in PATROL gets stunned (push STUNNED), then resumes PATROL (pop).

```
struct PushdownFSM {
    state_stack: Stack<State>  // top = current state
}

function pushdown_push(fsm, entity, new_state):
    if not fsm.state_stack.empty():
        fsm.state_stack.top().on_pause(entity)  // pause, don't exit
    fsm.state_stack.push(new_state)
    new_state.on_enter(entity)

function pushdown_pop(fsm, entity):
    old_state = fsm.state_stack.pop()
    old_state.on_exit(entity)
    if not fsm.state_stack.empty():
        fsm.state_stack.top().on_resume(entity)

// Example: player pauses game
// Stack: [GAMEPLAY] -> push PAUSE -> [GAMEPLAY, PAUSE]
// Unpause: pop -> [GAMEPLAY] (resumes exactly where it left off)
```

#### Hierarchical State Machine (HSM)

States can contain sub-states. The "Combat" state might contain "Melee" and "Ranged" sub-states. Transitions at the parent level (Combat -> Flee) exit all sub-states automatically. Reduces transition explosion in complex AI.

#### Concurrent FSM

Multiple parallel FSMs on same entity. `n + m` states instead of `n * m`. Example: separate FSMs for locomotion (idle/walk/run) and combat (passive/attacking/blocking).

---

### 3.6 Command Pattern

Encapsulates an action as an object. Enables undo/redo, replay, and network command queues.

```
struct Command {
    execute: (world) -> void
    undo: (world) -> void
}

// Move command
function create_move_command(entity_id, from_pos, to_pos):
    return Command(
        execute = (world) => world.set_position(entity_id, to_pos),
        undo    = (world) => world.set_position(entity_id, from_pos)
    )

// Command history for undo/redo
struct CommandHistory {
    executed: Stack<Command>
    undone: Stack<Command>
}

function do_command(history, world, cmd):
    cmd.execute(world)
    history.executed.push(cmd)
    history.undone.clear()  // new action invalidates redo stack

function undo(history, world):
    if history.executed.empty(): return
    cmd = history.executed.pop()
    cmd.undo(world)
    history.undone.push(cmd)

function redo(history, world):
    if history.undone.empty(): return
    cmd = history.undone.pop()
    cmd.execute(world)
    history.executed.push(cmd)
```

**Networking use case:** In lockstep multiplayer, each player sends commands (not state). All clients execute the same sequence of commands deterministically. Combined with fixed-point math, this guarantees identical simulation on every machine.

```
// Network command protocol
struct NetworkCommand {
    frame_number: int       // when to execute
    player_id: int
    command: Command
}

// Each frame:
// 1. Collect local input -> create command
// 2. Send command to all peers
// 3. Wait for all peers' commands for this frame
// 4. Execute all commands in deterministic order (sorted by player_id)
// 5. Advance simulation by one fixed timestep
```

**Replay system:** Record all commands with frame numbers. To replay, reset world to initial state and re-execute commands in order.

**Input rebinding:** Map inputs to command objects, not direct actions. Swap the mapping for rebinding without touching game logic.

---

## 4. Procedural Generation Math

### 4.1 Noise Functions

Noise generates pseudo-random but coherent values -- smooth variations rather than pure static. The foundation of procedural terrain, textures, clouds, and organic-looking content.

#### Perlin Noise (1983)

Created by Ken Perlin. Generates smooth, gradient-based noise. Each integer grid point has a random gradient vector; values between points are interpolated.

```
// Simplified 2D Perlin noise concept
function perlin_2d(x, y):
    // 1. Determine grid cell
    x0 = floor(x); x1 = x0 + 1
    y0 = floor(y); y1 = y0 + 1

    // 2. Get gradient vectors at each corner (from permutation table)
    g00 = gradient(hash(x0, y0))
    g10 = gradient(hash(x1, y0))
    g01 = gradient(hash(x0, y1))
    g11 = gradient(hash(x1, y1))

    // 3. Compute distance vectors from each corner to point
    dx = x - x0; dy = y - y0
    d00 = dot(g00, Vec2(dx,     dy))
    d10 = dot(g10, Vec2(dx - 1, dy))
    d01 = dot(g01, Vec2(dx,     dy - 1))
    d11 = dot(g11, Vec2(dx - 1, dy - 1))

    // 4. Interpolate using smoothstep (fade function)
    sx = smootherstep(dx)
    sy = smootherstep(dy)
    top    = lerp(d00, d10, sx)
    bottom = lerp(d01, d11, sx)
    return lerp(top, bottom, sy)

// Output range: approximately [-1, 1] (can slightly exceed)
```

**Artifact:** Axis-aligned bias in 2D (grid structure bleeds through). Simplex noise fixes this.

#### Simplex Noise (2001)

Perlin's improvement. Uses a simplex (triangle in 2D, tetrahedron in 3D) instead of a hypercube. Fewer multiplications, no directional artifacts, scales better to higher dimensions.

```
// Simplex noise advantages over Perlin:
// - O(n^2) complexity vs O(2^n) for Perlin in n dimensions
// - No axis-aligned artifacts
// - Better gradient distribution
// - 3D: 4 gradient lookups vs 8 for Perlin

// Most implementations use the reference code by Stefan Gustavson
// or the OpenSimplex variant (public domain, avoids Perlin's patent)
```

#### Worley Noise (Cellular/Voronoi Noise, 1996)

Generates cell-like patterns. For each point, compute distance to nearest feature point (or 2nd nearest, etc.). Produces patterns resembling stone walls, biological cells, water caustics.

```
function worley_2d(x, y):
    cell_x = floor(x)
    cell_y = floor(y)
    min_dist = INF

    // Check 3x3 neighborhood of cells
    for dx in -1..1:
        for dy in -1..1:
            cx = cell_x + dx
            cy = cell_y + dy
            // Deterministic random point within cell
            feature_x = cx + hash_float(cx, cy, 0)
            feature_y = cy + hash_float(cx, cy, 1)
            dist = distance(Vec2(x, y), Vec2(feature_x, feature_y))
            min_dist = min(min_dist, dist)

    return min_dist

// F2 - F1 (second nearest minus nearest) creates ridge patterns
// Great for cracked earth, stone walls, stained glass
```

#### Fractal Brownian Motion (fBm)

Layer multiple noise octaves at increasing frequency and decreasing amplitude. Produces natural-looking detail at multiple scales -- like real terrain, coastlines, clouds.

```
function fbm(x, y, octaves, lacunarity, persistence):
    // lacunarity: frequency multiplier per octave (typically 2.0)
    // persistence: amplitude multiplier per octave (typically 0.5)
    total = 0
    frequency = 1.0
    amplitude = 1.0
    max_value = 0    // for normalization

    for i in 0..octaves:
        total += noise(x * frequency, y * frequency) * amplitude
        max_value += amplitude
        frequency *= lacunarity
        amplitude *= persistence

    return total / max_value  // normalize to [-1, 1]

// Typical terrain recipe:
// fbm(x, y, octaves=6, lacunarity=2.0, persistence=0.5)
// Low octaves = rolling hills, high octaves = jagged mountains
```

#### Domain Warping

Feed noise output back as input coordinates. Creates swirling, organic-looking distortions.

```
function domain_warp(x, y):
    // First layer of warping
    qx = fbm(x + 0.0, y + 0.0)
    qy = fbm(x + 5.2, y + 1.3)  // offset to decorrelate

    // Second layer (optional, creates more complex patterns)
    rx = fbm(x + 4.0 * qx + 1.7, y + 4.0 * qy + 9.2)
    ry = fbm(x + 4.0 * qx + 8.3, y + 4.0 * qy + 2.8)

    return fbm(x + 4.0 * rx, y + 4.0 * ry)
```

---

### 4.2 Wave Function Collapse (WFC)

Constraint-satisfaction algorithm for procedural generation. Given a set of tiles and adjacency rules (which tiles can be neighbors), WFC fills a grid such that all constraints are satisfied. Produces output that looks hand-designed.

```
// WFC algorithm (tile-based, simplified)
function wfc(grid_width, grid_height, tiles, adjacency_rules):
    // Initialize: every cell can be any tile
    grid = 2D array of sets
    for each cell:
        grid[x][y] = set(all_tiles)

    while any cell has more than one possibility:
        // 1. OBSERVE: find cell with lowest entropy (fewest possibilities)
        cell = find_min_entropy_cell(grid)
        if cell == null:
            return CONTRADICTION  // unsolvable

        // 2. COLLAPSE: randomly pick one tile for this cell
        chosen = random_weighted(cell.possibilities)
        grid[cell.x][cell.y] = {chosen}

        // 3. PROPAGATE: update neighbors based on adjacency rules
        propagate(grid, cell, adjacency_rules)

    return grid

function propagate(grid, collapsed_cell, rules):
    stack = [collapsed_cell]
    while stack not empty:
        current = stack.pop()
        for neighbor in get_neighbors(current):
            // Filter neighbor's possibilities by adjacency rules
            allowed = set()
            for my_tile in grid[current.x][current.y]:
                for neighbor_tile in rules.allowed_neighbors(my_tile, direction):
                    allowed.add(neighbor_tile)

            old_count = len(grid[neighbor.x][neighbor.y])
            grid[neighbor.x][neighbor.y] &= allowed  // intersection

            if len(grid[neighbor.x][neighbor.y]) == 0:
                raise Contradiction  // backtrack needed

            if len(grid[neighbor.x][neighbor.y]) < old_count:
                stack.push(neighbor)  // possibilities reduced, propagate further
```

**Use cases:** 2D tilemaps, dungeon generation, texture synthesis, Sudoku-like puzzles, level design.
**Key insight:** WFC doesn't generate -- it *selects under constraints*. Quality depends entirely on the input tileset and rules.
**Variants:** Tile WFC (explicit adjacency rules, better for levels/dungeons) vs. Overlapping WFC (learns rules from sample image, better for textures/pixel art). Analogous to solving Sudoku.

---

### 4.3 L-Systems

Formal grammar for generating fractal structures. Start with an axiom string, apply production rules iteratively, then interpret the result as drawing commands. Used for plants, trees, branching structures, city layouts.

```
// L-System definition
struct LSystem {
    axiom: string
    rules: HashMap<char, string>
    angle: float
    iterations: int
}

// Example: Koch snowflake
// Axiom: "F--F--F"
// Rules: F -> "F+F--F+F"
// Angle: 60 deg

// Example: Simple plant
// Axiom: "X"
// Rules: X -> "F+[[X]-X]-F[-FX]+X", F -> "FF"
// Angle: 25 deg

function generate(lsystem):
    current = lsystem.axiom
    for i in 0..lsystem.iterations:
        next = ""
        for char in current:
            if char in lsystem.rules:
                next += lsystem.rules[char]
            else:
                next += char
        current = next
    return current

// Turtle graphics interpretation
function interpret(commands, angle, step_size):
    turtle = Turtle(pos=origin, dir=up)
    stack = []

    for char in commands:
        match char:
            'F': turtle.forward(step_size); draw_line()
            '+': turtle.rotate(angle)
            '-': turtle.rotate(-angle)
            '[': stack.push(turtle.save_state())   // branch
            ']': turtle.restore_state(stack.pop())  // return from branch
```

**Stochastic L-Systems:** Use probabilities on rules for natural variation. `F -> "F[+F]F[-F]F" (70%)` or `F -> "F[+F]F" (30%)`.

---

### 4.4 Poisson Disk Sampling

Places points with a minimum distance guarantee -- no two points closer than `r`. Produces natural-looking distributions (tree placement, star fields, enemy spawns, texture stippling). Visually far superior to uniform random or grid placement.

```
// Bridson's algorithm -- O(n) fast Poisson disk sampling
function poisson_disk_sampling(width, height, min_dist, max_attempts=30):
    cell_size = min_dist / sqrt(2)
    grid = 2D array indexed by (floor(x/cell_size), floor(y/cell_size))
    points = []
    active = []

    // Seed with first random point
    p0 = random_point(width, height)
    points.append(p0)
    active.append(p0)
    grid_insert(grid, p0)

    while active not empty:
        // Pick a random active point
        idx = random_int(0, len(active) - 1)
        center = active[idx]
        found = false

        for attempt in 0..max_attempts:
            // Generate candidate in annulus [min_dist, 2*min_dist]
            angle = random() * 2 * PI
            radius = min_dist + random() * min_dist
            candidate = Vec2(
                center.x + radius * cos(angle),
                center.y + radius * sin(angle)
            )

            if in_bounds(candidate, width, height):
                // Check nearby grid cells for conflicts
                if no_point_within(grid, candidate, min_dist):
                    points.append(candidate)
                    active.append(candidate)
                    grid_insert(grid, candidate)
                    found = true
                    break

        if not found:
            active.remove(idx)  // no valid neighbors, deactivate

    return points
```

---

### 4.5 Cellular Automata

Local rules applied iteratively to a grid. Each cell's next state depends on its current state and its neighbors' states. Generates caves, organic shapes, erosion patterns, fire spread, and Conway's Game of Life.

```
// Cave generation using cellular automata
function generate_cave(width, height, fill_prob=0.45, iterations=5):
    // 1. Random initialization
    grid = 2D array
    for x, y in grid:
        grid[x][y] = WALL if random() < fill_prob else FLOOR

    // 2. Apply automaton rules
    for i in 0..iterations:
        new_grid = copy(grid)
        for x in 1..width-2:
            for y in 1..height-2:
                wall_count = count_neighbors(grid, x, y, WALL)
                // B5678/S45678 -- "4-5 rule"
                if grid[x][y] == WALL:
                    new_grid[x][y] = WALL if wall_count >= 4 else FLOOR
                else:
                    new_grid[x][y] = WALL if wall_count >= 5 else FLOOR
        grid = new_grid

    return grid

function count_neighbors(grid, x, y, state):
    count = 0
    for dx in -1..1:
        for dy in -1..1:
            if dx == 0 and dy == 0: continue
            if grid[x+dx][y+dy] == state:
                count += 1
    return count
```

**Tuning the rule:** The birth/survival thresholds control the look. Lower birth threshold = more open caves. Higher survival threshold = smoother walls. Run a flood-fill after generation to ensure connectivity (or connect isolated caves with tunnels).

---

### 4.6 Marching Squares / Cubes

Converts a scalar field (noise, distance field, density) into polygon geometry. Marching squares produces 2D contour lines; marching cubes produces 3D triangle meshes.

```
// Marching Squares (2D) -- 16 possible configurations per cell
// Each cell has 4 corners, each either inside or outside the threshold
// 2^4 = 16 cases, reduced to ~6 unique cases with rotation/reflection

function marching_squares(field, threshold, cell_size):
    contours = []
    for x in 0..field.width-2:
        for y in 0..field.height-2:
            // Sample 4 corners
            tl = field[x][y+1]
            tr = field[x+1][y+1]
            br = field[x+1][y]
            bl = field[x][y]

            // Build case index (4-bit binary)
            case_index = 0
            if tl >= threshold: case_index |= 8
            if tr >= threshold: case_index |= 4
            if br >= threshold: case_index |= 2
            if bl >= threshold: case_index |= 1

            // Look up edge configuration and interpolate vertex positions
            edges = CASE_TABLE[case_index]
            for edge_pair in edges:
                v1 = interpolate_edge(edge_pair[0], threshold, ...)
                v2 = interpolate_edge(edge_pair[1], threshold, ...)
                contours.append(Line(v1, v2))

    return contours

// Marching Cubes (3D): same idea but 8 corners, 256 cases, outputs triangles
// Uses a 256-entry lookup table mapping corner configurations to triangle lists
// Each cube can produce 0-5 triangles
// Paul Bourke's reference implementation is the standard starting point
```

**Dual contouring:** Alternative to marching cubes that better preserves sharp features. Uses Hermite data (position + normal at edge intersections) and QEF (Quadratic Error Function) minimization to place vertices.

---

## 5. Randomness in Games

### 5.1 PCG Generators

PCG (Permuted Congruential Generator, Melissa O'Neill, 2014) is the modern standard for game RNG. Fast, small state, excellent statistical quality, trivially seedable.

```
// PCG-XSH-RR (32-bit output, 64-bit state) -- recommended variant
struct PCG {
    state: uint64
    increment: uint64   // must be odd
}

function pcg_next(rng):
    old_state = rng.state
    rng.state = old_state * 6364136223846793005 + rng.increment
    xorshifted = ((old_state >> 18) ^ old_state) >> 27
    rot = old_state >> 59
    return (xorshifted >> rot) | (xorshifted << ((-rot) & 31))

function pcg_seed(seed, sequence):
    rng = PCG(state=0, increment=(sequence << 1) | 1)
    pcg_next(rng)
    rng.state += seed
    pcg_next(rng)
    return rng
```

**Properties:** Small state (64 bits vs. Mersenne Twister's 2.5 KB), passes TestU01 and PractRand, multiple streams via stream IDs.

### 5.2 Seeded RNG

Same seed = same sequence. Critical for procedural generation reproducibility, replays, and debugging.

```
// Seed from world coordinates (deterministic terrain)
function terrain_height(world_x, world_y):
    seed = hash(world_x, world_y)
    rng = pcg_seed(seed, 0)
    return fbm_with_rng(rng, world_x, world_y)

// Seed from run ID (roguelike world gen)
function generate_dungeon(run_seed):
    rng = pcg_seed(run_seed, 0)
    // All procedural decisions use this rng
    // Same run_seed always produces the same dungeon
```

### 5.3 Weighted Random Selection

Select from options with unequal probabilities. Three approaches by use case.

```
// 1. Linear scan -- simple, good for small lists. O(n)
function weighted_random(items, weights):
    total = sum(weights)
    roll = random() * total
    cumulative = 0
    for i, weight in enumerate(weights):
        cumulative += weight
        if roll <= cumulative:
            return items[i]

// 2. Binary search on cumulative weights -- O(log n) per selection
function weighted_random_binary(items, cumulative_weights, total):
    roll = random() * total
    index = binary_search(cumulative_weights, roll)
    return items[index]

// 3. Alias method -- O(1) per selection after O(n) setup
//    Best for drawing many samples from the same distribution
//    (loot tables, enemy spawns, tile selection)
```

### 5.4 Loot Tables

```
struct LootTable {
    entries: List<LootEntry>
    // Each entry: { item, weight, min_count, max_count, conditions }
}

// Tiered loot table (roll rarity first, then item within rarity)
RARITY_WEIGHTS = { COMMON: 60, UNCOMMON: 25, RARE: 10, EPIC: 4, LEGENDARY: 1 }

function roll_loot(table, rng, luck_bonus=0):
    // Adjust weights by luck
    adjusted = {r: max(1, w - luck_bonus if r == COMMON else w + luck_bonus/4)
                for r, w in RARITY_WEIGHTS}
    rarity = weighted_random(adjusted.keys(), adjusted.values(), rng)
    items_of_rarity = table.filter(rarity=rarity)
    return weighted_random(items_of_rarity, rng)
```

**Anti-frustration mechanisms:**
- **Pity systems:** After each miss, reduce non-guaranteed weights. Soft guarantee converging to 100%
- **Pseudo-random distribution (PRD):** Used in Dota 2. Probability starts low, increases per failure. Expected value matches stated probability, variance much lower

### 5.5 Shuffle Bags

Pure random can produce frustrating streaks (5 misses in a row at 80% hit chance). Shuffle bags guarantee statistical fairness over a window.

```
struct ShuffleBag {
    template: List<Item>   // e.g., [HIT, HIT, HIT, HIT, MISS] for 80% hit rate
    current: List<Item>    // shuffled copy, drawn from
}

function shuffle_bag_next(bag):
    if bag.current is empty:
        bag.current = copy(bag.template)
        shuffle(bag.current)
    return bag.current.pop()

// Guarantees: in every 5 draws, exactly 4 hits and 1 miss
// No streaks longer than 2 * bag_size at the boundary
```

**Real-world examples:**
- **Tetris:** 7-bag -- each set of 7 pieces contains exactly one of each type, shuffled
- **XCOM:** Weighted random with hidden bonuses after misses
- **Gacha games:** Pity timers (hard guarantee after N pulls)

```
// Pity counter variant: increase probability per consecutive failure
function pity_system(base_chance, failures, pity_increment):
    return min(1.0, base_chance + failures * pity_increment)
```

---

## 6. Learning Priority by Game Type

### 2D Platformer (Start Here)

| Priority | Topic | Why |
|---|---|---|
| 1 | Vectors (2D) | Movement, gravity, jump arcs |
| 2 | AABB collision | Tile-based collision, platforms |
| 3 | Trigonometry (basic) | Projectile angles, circular motion |
| 4 | State machines | Player states (idle, run, jump, attack) |
| 5 | Lerp / easing | Camera follow, UI animation |
| 6 | Tilemaps + grid spatial | Level layout, collision grid |
| 7 | Cellular automata | Procedural cave generation |
| 8 | Sprite sorting | Layer ordering |

### Top-Down RPG

| Priority | Topic | Why |
|---|---|---|
| 1 | Vectors (2D) | Movement, NPC AI |
| 2 | A* pathfinding | NPC navigation |
| 3 | AABB + circle collision | Hitboxes, interaction zones |
| 4 | State machines | NPC AI, dialog, combat |
| 5 | Event systems | Quest triggers, dialog events |
| 6 | Weighted random + loot tables | Item drops, encounter tables |
| 7 | Quadtree | Large maps with many entities |
| 8 | Noise (Perlin/Simplex) | World map generation |

### RTS / Strategy

| Priority | Topic | Why |
|---|---|---|
| 1 | Flow fields | Mass unit pathfinding |
| 2 | Spatial partitioning (grid + quadtree) | Selection, range queries |
| 3 | ECS | Thousands of units |
| 4 | Fixed-point math | Deterministic lockstep multiplayer |
| 5 | Command pattern | Networking, replay |
| 6 | A* / NavMesh | Single-unit pathfinding |
| 7 | SAT or GJK | Unit collision, formation |
| 8 | Noise + WFC | Map generation |

### 3D First-Person Shooter

| Priority | Topic | Why |
|---|---|---|
| 1 | Vectors (3D) | Movement, camera, aiming |
| 2 | Matrices (MVP pipeline) | Rendering, transforms |
| 3 | Quaternions | Camera rotation, weapon sway |
| 4 | Raycasting | Hitscan weapons, line of sight |
| 5 | AABB + sphere collision | Physics, triggers |
| 6 | NavMesh | AI navigation |
| 7 | BSP / octree | Level geometry, visibility |
| 8 | Object pooling | Bullets, particles, decals |

### Roguelike / Procedural

| Priority | Topic | Why |
|---|---|---|
| 1 | Cellular automata | Cave generation |
| 2 | BSP (for room placement) | Dungeon layout |
| 3 | A* pathfinding | Corridor connections, AI |
| 4 | Noise (fBm) | Terrain, biome distribution |
| 5 | WFC | Tile-based level generation |
| 6 | Poisson disk sampling | Object placement |
| 7 | Shuffle bags + seeded RNG | Fair loot, reproducible runs |
| 8 | L-systems | Branching structures (trees, rivers) |

### Universal Learning Order (Any Genre)

If starting from zero and targeting genre flexibility:

1. **Vectors** (add, subtract, normalize, dot product, magnitude)
2. **Basic trig** (sin, cos, atan2)
3. **AABB collision**
4. **Lerp and easing**
5. **A* pathfinding**
6. **State machines**
7. **Matrices** (2D transforms first, then MVP)
8. **Spatial partitioning** (grid, then quadtree)
9. **Noise** (Perlin/Simplex, then fBm)
10. **ECS** (when entity count demands it)
11. **Quaternions** (when you go 3D)
12. **GJK / SAT** (when AABB isn't enough)

---

## 7. Essential Resources

### Books

| Book | Author | Focus | Level |
|---|---|---|---|
| *Game Programming Patterns* | Robert Nystrom | Architecture (FSM, command, observer, ECS, pooling) | Intermediate |
| *Mathematics for 3D Game Programming & Computer Graphics* (3rd ed.) | Eric Lengyel | Linear algebra, transforms, rendering math | Intermediate-Advanced |
| *Real-Time Collision Detection* | Christer Ericson | Collision algorithms, spatial partitioning, optimization | Advanced |
| *Foundations of Game Engine Development Vol. 1: Mathematics* | Eric Lengyel | Vectors, matrices, transforms, quaternions | Beginner-Intermediate |
| *Essential Mathematics for Games and Interactive Applications* (3rd ed.) | Van Verth & Bishop | Comprehensive game math reference | Intermediate |
| *Computational Geometry* (3rd ed.) | de Berg et al. | Convex hulls, Voronoi, Delaunay, range trees | Advanced |
| *Physics for Game Developers* | Bourg & Bywalec | Rigid body dynamics, forces, constraints | Intermediate |
| *Procedural Generation in Game Design* | Short & Adams | Design-focused proc-gen across genres | Beginner-Intermediate |
| *Game Programming Algorithms and Techniques* | Sanjay Madhav | Platform-agnostic survey: graphics, physics, AI, networking | Intermediate |

### Websites

| Resource | URL | Focus |
|---|---|---|
| **Red Blob Games** | [redblobgames.com](https://www.redblobgames.com/) | Interactive visualizations: pathfinding, hex grids, noise, map gen, flow fields. Best visual explanations of game algorithms anywhere |
| **Game Programming Patterns** | [gameprogrammingpatterns.com](https://gameprogrammingpatterns.com/) | Free online version of Nystrom's book. Pattern-per-chapter format |
| **Gaffer On Games** | [gafferongames.com](https://gafferongames.com/) | Networking, floating-point determinism, physics integration |
| **Inigo Quilez** | [iquilezles.org](https://iquilezles.org/) | SDF, raymarching, noise, fBm, proc-gen math. GPU-focused |
| **Scratchapixel** | [scratchapixel.com](https://www.scratchapixel.com/) | Rendering math from first principles -- ray tracing, rasterization |
| **The Book of Shaders** | [thebookofshaders.com](https://thebookofshaders.com/) | GLSL, noise, patterns, generative art |
| **Boris the Brave** | [boristhebrave.com](https://www.boristhebrave.com/) | WFC deep-dives, constraint-based generation |
| **Catlike Coding** | [catlikecoding.com](https://catlikecoding.com/) | Unity tutorials with deep math explanations |
| **Metanet Software** | [metanetsoftware.com](https://metanetsoftware.com/) | 2D collision detection and response (N Tutorial series) |
| **Lodev Raycasting** | [lodev.org/cgtutor/raycasting.html](https://lodev.org/cgtutor/raycasting.html) | Complete DDA raycasting tutorial (Wolfenstein 3D-style) |
| **PCG Random** | [pcg-random.org](https://www.pcg-random.org/) | Algorithm spec, benchmarks, implementation reference |

### Video

| Resource | Focus |
|---|---|
| **Coding Math** (YouTube, Keith Peters) | Visual math for game dev: trig, vectors, easing, particles, physics |
| **3Blue1Brown** (YouTube) | Linear algebra intuition (Essence of Linear Algebra series) |
| **Sebastian Lague** (YouTube) | Proc-gen, pathfinding, marching cubes, raymarching -- beautifully visualized |
| **Javidx9 / OneLoneCoder** (YouTube) | C++ game engine from scratch, raycasting, algorithms |
| **Freya Holmer** (YouTube) | Math for game devs: vectors, interpolation, Bezier, splines -- excellent visual teaching |
| **GDC Vault** | Free GDC talks on AI, physics, proc-gen, architecture |

### Tools & Libraries

| Tool | Language | Purpose |
|---|---|---|
| **glm** | C++ | OpenGL mathematics library (vectors, matrices, quaternions) |
| **nalgebra** | Rust | Linear algebra for game engines |
| **Recast/Detour** | C/C++ | Industry-standard NavMesh generation and pathfinding |
| **FastNoiseLite** | Multi-language | Noise generation (Perlin, Simplex, Cellular, fBm) |
| **Dear ImGui** | C++ | Immediate mode GUI for debug visualization |
| **EnTT** | C++ | Header-only ECS |

---

## 8. Key Takeaways

1. **Vectors are the foundation of everything.** Master dot product, normalize, and projection before anything else. Every game algorithm -- collision, pathfinding, physics, rendering -- is built on vector operations. If you understand what the dot product *means geometrically*, half of game math becomes intuitive.

2. **Two-phase collision detection is universal.** Broad phase (spatial partitioning) reduces O(n^2) to manageable candidate pairs; narrow phase (AABB/SAT/GJK) does precise checks. Never skip broad phase. Choose algorithm by entity count and shape complexity, not by sophistication.

3. **Data layout determines performance more than algorithm choice.** ECS's cache-friendly SoA layout can make a naive O(n) system outperform a clever O(log n) system with scattered memory access. When thousands of entities are involved, think about *where data lives in memory* before thinking about algorithmic complexity. Unity DOTS reports 50-100x improvements.

4. **Procedural generation is layered noise + constraints.** A single noise function is boring. Layer it (fBm), warp it (domain warping), threshold it (biomes), and combine it with cellular automata and Poisson sampling to generate worlds that feel hand-crafted. fBm handles continuous terrain; WFC handles discrete tile placement; cellular automata + marching cubes handles cave geometry.

5. **Determinism is a design decision with cascading consequences.** If your game needs replays, lockstep networking, or reproducible procedural generation, commit to determinism early -- fixed-point math, seeded RNG, sorted processing order, command pattern. Retrofitting determinism onto a floating-point codebase is a rewrite, not a refactor.

---

## Appendix: Quick Reference Formulas

```
// Distance between two points (avoid sqrt when comparing)
dist_sq = (b.x-a.x)^2 + (b.y-a.y)^2

// Angle from a to b
angle = atan2(b.y - a.y, b.x - a.x)

// Point on circle
x = cx + r * cos(theta);  y = cy + r * sin(theta)

// Rotate point around origin by angle theta
x' = x * cos(theta) - y * sin(theta)
y' = x * sin(theta) + y * cos(theta)

// Lerp
result = a + (b - a) * t

// Frame-rate independent lerp
result = target + (current - target) * exp(-rate * dt)

// Dot product -> angle
cos(theta) = dot(a, b) / (|a| * |b|)

// Cross product magnitude -> signed area
cross_2d = a.x * b.y - a.y * b.x

// AABB overlap (2D)
overlap = a.min.x <= b.max.x AND a.max.x >= b.min.x
      AND a.min.y <= b.max.y AND a.max.y >= b.min.y

// Circle overlap
overlap = dist_sq(a, b) <= (r_a + r_b)^2

// Reflect vector off surface
reflected = v - 2 * dot(v, n) * n

// A* heuristic (octile for 8-dir grid)
h = max(dx, dy) + (sqrt(2) - 1) * min(dx, dy)

// Noise octave layering (fBm)
value = sum(amplitude_i * noise(pos * frequency_i))
frequency_i = base_freq * lacunarity^i
amplitude_i = base_amp * persistence^i
```

---

## Sources

- [Pikuma: Math for Game Developers](https://pikuma.com/blog/math-for-game-developers)
- [DEV Community: Matrices and Vectors in Game Development](https://dev.to/fkkarakurt/matrices-and-vectors-in-game-development-67h)
- [Wolfire Games: Linear Algebra for Game Developers](https://blog.wolfire.com/2009/07/linear-algebra-for-game-developers-part-1/)
- [Math for Game Development: What to Learn](https://www.matecdev.com/posts/math-for-game-development.html)
- [MDN: 3D Collision Detection](https://developer.mozilla.org/en-US/docs/Games/Techniques/3D_collision_detection)
- [Toptal: Video Game Physics - Collision Detection](https://www.toptal.com/game/video-game-physics-part-ii-collision-detection-for-solid-objects)
- [DEV Community: Math Behind Bounding Box Collision](https://dev.to/pratyush_mohanty_6b8f2749/the-math-behind-bounding-box-collision-detection-aabb-vs-obbseparate-axis-theorem-1gdn)
- [NumberAnalytics: Collision Detection Algorithms](https://www.numberanalytics.com/blog/ultimate-guide-collision-detection-algorithms-game-development)
- [Medium: Quaternion 3D Rotation](https://medium.com/@ratwolf/quaternion-3d-rotation-32a3de61a373)
- [CompuTools: Gimbal Lock Guide](https://www.compu-tools.com/blog/2026-03-07-gimbal-lock/)
- [Unity Manual: Quaternion and Euler Rotations](https://docs.unity3d.com/6000.3/Documentation/Manual/QuaternionAndEulerRotationsInUnity.html)
- [Wikipedia: SLERP](https://en.wikipedia.org/wiki/Slerp)
- [Procedural Generation Using WFC](https://blog.ptidej.net/procedural-generation-using-wave-function-collapse/)
- [Generalist Programmer: Procedural Generation in Games](https://generalistprogrammer.com/procedural-generation-games)
- [Wikipedia: Perlin Noise](https://en.wikipedia.org/wiki/Perlin_noise)
- [Boris the Brave: Infinite WFC](https://www.boristhebrave.com/2021/11/08/infinite-modifying-in-blocks/)
- [Unity ECS](https://unity.com/ecs)
- [Wikipedia: Entity Component System](https://en.wikipedia.org/wiki/Entity_component_system)
- [Generalist Programmer: ECS Architecture Tutorial](https://generalistprogrammer.com/tutorials/entity-component-system-complete-ecs-architecture-tutorial)
- [GitHub: SanderMertens/ecs-faq](https://github.com/SanderMertens/ecs-faq)
- [Unity DOTS](https://unity.com/dots)
- [Game Programming Patterns: Spatial Partition](https://gameprogrammingpatterns.com/spatial-partition.html)
- [Game Developer: Octree Partitioning Techniques](https://www.gamedeveloper.com/programming/octree-partitioning-techniques)
- [Piko3D: Dynamic Octree Tutorial](https://www.piko3d.net/tutorials/space-partitioning-tutorial-piko3ds-dynamic-octree/)
- [Alan Zucconi: Linear Interpolation](https://www.alanzucconi.com/2021/01/24/linear-interpolation/)
- [Freya Holmer: Bezier Curves](https://acegikmo.medium.com/the-ever-so-lovely-b%C3%A9zier-curve-eb27514da3bf)
- [GameDev.net: Lerp Introduction](https://gamedev.net/tutorials/programming/general-and-gameplay-programming/a-brief-introduction-to-lerp-r4954/)
- [PCG Random: RNG Basics](https://www.pcg-random.org/rng-basics.html)
- [Wikipedia: Permuted Congruential Generator](https://en.wikipedia.org/wiki/Permuted_congruential_generator)
- [Medium: RNG in Video Games](https://medium.com/@naomijoyce/random-number-generation-in-video-games-dda985c5652f)
- [Game Developer: Classic Games and RNG](https://www.gamedeveloper.com/programming/how-classic-games-make-smart-use-of-random-number-generation)
- [Red Blob Games: Introduction to A*](https://www.redblobgames.com/pathfinding/a-star/introduction.html)
- [Red Blob Games: Flow Field Pathfinding](https://www.redblobgames.com/blog/2024-04-27-flow-field-pathfinding/)
- [GameDev.net: NavMeshes and Pathfinding](https://gamedev.net/tutorials/programming/artificial-intelligence/navigation-meshes-and-pathfinding-r4880/)
