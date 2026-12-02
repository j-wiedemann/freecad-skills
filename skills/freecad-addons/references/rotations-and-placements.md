# Rotations and placements

This reference covers the `App.Rotation` and `App.Placement` API for FreeCAD
1.1+: constructing rotations, composing them in the right order, rotating
about a point, and the angle-unit and copy traps that break otherwise correct
code. Placement appears on every `App::GeoFeature`-derived object and drives
attachment, link arrays, and PartDesign features; the object-level rules are
in `references/document-objects.md`.

The rotation algebra and several of the examples are adapted from Ed Williams
(edwilliams16),
[The Rotation API in FreeCAD](https://blog.freecad.org/2023/01/16/the-rotation-api-in-freecad/),
FreeCAD Blog, January 2023. Adapted with the author's explicit permission
(PR #4 comment, Dec 2, 2026).

## 1. Placement basics

A `Placement` applies a rotation about the object's own origin, then a
translation. `Base` (an `App.Vector`) is where the origin ends up; `Rotation`
(an `App.Rotation`) is the orientation applied first.

```python
import FreeCAD as App

doc = App.ActiveDocument
box = doc.addObject("Part::Box", "Box")

box.Placement = App.Placement(
    App.Vector(10, 0, 0),                   # Base: origin location
    App.Rotation(App.Vector(0, 0, 1), 20),  # 20° about z, applied first
)
```

Rules:

- **Reading `obj.Placement` returns a detached copy.** In-place changes such
  as `obj.Placement.Base = ...` or `obj.Placement.rotate(...)` are silently
  discarded. Mutate a local value and assign it back:

```python
pl = box.Placement
pl.Base = App.Vector(10, 0, 0)
box.Placement = pl
```

- Changing `Placement` moves the shape immediately and doesn't re-run the
  object's own `execute()`, but it does mark the object touched. Recompute if
  anything depends on it.
- Read or write the components as `pl.Base` (a `Vector`) and `pl.Rotation`
  (a `Rotation`, or a 4-float quaternion tuple on assignment).
- A `Placement` also converts to and from a matrix: `pl.toMatrix()`,
  `pl.Matrix`, and `App.Placement(matrix)`. Building from a matrix uses only
  its rotation part and translation; scaling is silently dropped.
- Coin3D has its own `SbRotation` type for the scene graph; do not confuse
  the two, and see `references/pivy-coin.md` before touching Coin rotations.

## 2. Rotation constructors

| Constructor | Result |
|---|---|
| `App.Rotation()` | Identity rotation. |
| `App.Rotation(rot)` | Copy of another rotation. |
| `App.Rotation(axis, angle)` | Rotation about `axis`, angle in degrees. |
| `App.Rotation(axis, Radian=angle)` | Same, but the angle is in radians. The keyword is required; a positional angle is always degrees. `Degree=angle` also works as the keyword counterpart. |
| `App.Rotation(vec_from, vec_to)` | Minimal rotation taking the direction `vec_from` onto `vec_to`. |
| `App.Rotation(xdir, ydir, zdir, "ZXY")` | Axes with a priority order; full control of all three degrees of freedom. |
| `App.Rotation(yaw, pitch, roll)` | Intrinsic Z-Y'-X'' rotation, angles in degrees. |
| `App.Rotation(q0, q1, q2, q3)` | Quaternion `q = q0*i + q1*j + q2*k + q3`. |
| `App.Rotation(matrix)` / 9 or 16 floats | From the rotation part of a matrix. |
| `App.Rotation("ZYX", a, b, c)` | Named Euler sequence, angles in degrees. |

### Axis and angle

- The axis direction matters, its length does not: `Vector(1, 1, 1)` and
  `Vector(2, 2, 2)` are the same axis. `rot.RawAxis` is the axis as stored;
  `rot.Axis` is normalized.
- A zero-length axis does not raise. FreeCAD silently keeps the previous axis
  (a fresh rotation falls back to (0, 0, 1)). Validate axes computed from
  cross products before constructing a rotation.
- Axis/angle is not unique: `(axis, a)`, `(-axis, -a)`, and `(axis, a-360)`
  are the same rotation, and a rotation built from a matrix or a product may
  report a different pair than the one it was built from. Compare rotations
  with `rot.isSame(other, tol)`, never their `.Axis`/`.Angle` fields.

### Two directions

```python
vec1 = App.Vector(0, 0, 1)
vec2 = App.Vector(1, 0, 1)
rot = App.Rotation(vec1, vec2)
# equivalent, from first principles:
rot2 = App.Rotation(vec1.cross(vec2), Radian=vec1.getAngle(vec2))
rot.isSame(rot2, 1e-14)  # True
```

- `Vector.getAngle()` returns radians, hence the `Radian=` keyword (the
  default angle unit is degrees).
- Parallel vectors give the identity; anti-parallel vectors give 180° about
  an arbitrary perpendicular axis chosen by FreeCAD.
- This form fixes only two of the three degrees of freedom: the spin around
  `vec_to` is unspecified. When orientation matters beyond one direction
  (a profile on a normal, a tool on an edge), use the axes form below or
  compose a second rotation.

### Axes with a priority order

```python
rot = App.Rotation(
    App.Vector(1, 0, 0),  # desired X direction (hint)
    App.Vector(0, 0, 0),  # desired Y direction (ignored, see below)
    App.Vector(1, 0, 1),  # desired Z direction
    "ZXY",                # priority order, default when omitted
)
```

- The three vectors are the desired directions of the rotated X, Y, and Z
  axes; the string is the priority order.
- Priority semantics: the first axis in the string is mapped exactly onto its
  vector; the second uses only the component orthogonal to the first; the
  third axis is derived to complete a right-handed triad. With `"ZXY"` above,
  Z lands on (1, 0, 1), X on the component of (1, 0, 0) orthogonal to it, and
  Y is computed. The third vector is not ignored entirely: if the
  second-priority vector is zero or parallel to the first, the third vector
  is used as the fallback hint instead.
- The string must contain X, Y, and Z exactly once each. A zero vector
  silently demotes that axis's priority with an arbitrary fallback; do not
  rely on it.
- This constructor is the basis of the
  [O-X-Y attachment modes](https://wiki.freecad.org/O-X-Y_type_attachment_modes);
  `positionBySupport()` is the document-object side of that (see
  `references/document-objects.md`).

### Yaw, pitch, roll

`App.Rotation(yaw, pitch, roll)` composes intrinsic (body-fixed) rotations:
yaw about z, then pitch about the already-rotated y, then roll about the
already-rotated x. All angles are degrees, and the composition rule in
section 4 makes the equivalence exact:

```python
ypr = (
    App.Rotation(App.Vector(0, 0, 1), 20)  # yaw
    * App.Rotation(App.Vector(0, 1, 0), 30)  # pitch
    * App.Rotation(App.Vector(1, 0, 0), 40)  # roll
)
ypr.isSame(App.Rotation(20, 30, 40), 1e-14)  # True
```

At gimbal lock the pitch is ±90° and yaw/roll are reported by convention
(yaw forced to 0); do not expect unique angles there.

### Matrix, quaternion, Euler sequences

- `App.Rotation(matrix)` extracts the rotation part; use it when interop
  code hands you an `App.Matrix`.
- `rot.Q` is the quaternion as an `(x, y, z, w)` tuple; `rot.Matrix` is the
  rotation as an `App.Matrix`.
- Beyond yaw-pitch-roll, `App.Rotation(seq, a, b, c)` builds a named Euler
  sequence (e.g. `"XYZ"` extrinsic, `"IXYZ"` intrinsic); call
  `rot.toEulerAngles()` with no argument to list the accepted names.

## 3. Reading and comparing rotations

| Member | Use |
|---|---|
| `rot.Angle` | Rotation angle in **radians** (constructors take degrees). |
| `rot.Axis` | Normalized axis; (0, 0, 1) for the identity. |
| `rot.RawAxis` | Axis as stored, not normalized. |
| `rot.Q` | Quaternion `(x, y, z, w)` tuple. |
| `rot.Matrix` | Rotation as an `App.Matrix`. |
| `rot.Yaw` / `rot.Pitch` / `rot.Roll` | Intrinsic yaw-pitch-roll, in degrees. |
| `rot.getYawPitchRoll()` | The three angles as a tuple, in degrees. |
| `rot.toEulerAngles(seq)` | Euler angles of a named sequence, in degrees. |
| `rot.multVec(v)` / `rot * v` | Apply the rotation to a vector. |
| `rot.multiply(other)` / `rot * other` | Compose rotations (`rot * other` applies `other` first). |
| `rot ** n` | Same axis, angle multiplied by `n`; integer `n` only (`rot ** 0.5` raises `NotImplementedError`) — use `rot.slerp(other, t)` for fractions. (`pl ** t` accepts floats.) |
| `rot.inverted()` / `rot.invert()` | New inverse / in-place inverse. |
| `rot.slerp(other, t)` | Spherical interpolation toward `other`. |
| `rot.isSame(other, tol)` | Tolerant equality. |
| `rot.isIdentity(tol)` / `rot.isNull()` | Identity / zero-quaternion check. |

`==` (and `isSame` without a tolerance) compares quaternion components
exactly, treating `q` and `-q` as equal because both encode the same rotation.
Geometry code should use `isSame(other, tol)`. Note that `tol` is not an
angle: the check is `|q1·q2| >= 1 - tol/2`, so the angular tolerance is about
`2*sqrt(tol)` radians (`1e-14` means roughly 2e-7 rad).

## 4. Composing rotations and placements

`a * b` applies `b` first, then `a`, like nested function calls. So
`rot2 * rot1 * vector`, `rot2.multVec(rot1.multVec(vector))`, and
`(rot2 * rot1).multVec(vector)` are all equal, and `pl2 * pl1` places with
`pl1` first.

Rules:

- Both operands must be expressed in the same coordinate system.
- Rotations do not commute: `R * S` and `S * R` are generally different
  rotations.
- **Fixed (world) axes:** pre-multiply each new rotation, `total = new * total`.
- **Body axes:** post-multiply, `total = total * new`. Rotating about a body
  axis after `S` is the same as rotating about the corresponding world axis
  before `S`, because `R' * S == S * R` where `R' = S * R * S.inverted()`:

```python
from math import degrees

R = App.Rotation(App.Vector(1, 0, 0), 90)  # 90° about x
S = App.Rotation(App.Vector(0, 0, 1), 90)  # 90° about z
Rprime = S * R * S.inverted()  # 90° about the body x-axis, done after S
degrees(Rprime.Angle)          # 90.0
Rprime.Axis                    # Vector(0, 1, 0)
```

- A rotation composes with a placement directly, acting as a placement with
  zero translation: `pl * rot` rotates in the local (body) frame,
  `rot * pl` in the world frame.
- The global placement of a nested object is the product of the container
  placements, outermost first: `global = pl0 * pl1 * ... * plN`. When links
  are involved, prefer `App.GeoFeature.getGlobalPlacementOf(target, root, subname)`
  (a static method; the result does not depend on any instance) over
  hand-rolled chains (see `references/freecad-api-map.md`).

## 5. Rotation about a point

The three-argument center form of `Placement` rotates about a point other than
the origin, then translates:

```python
base = App.Vector(50, 0, 0)
center = App.Vector(0, 10, 0)
rotation = App.Rotation(App.Vector(1, 1, 1), 45)

direct = App.Placement(base, rotation, center)
```

It is exactly the translate-rotate-translate-back composition (rightmost
factor applies first):

```python
zero_rot = App.Rotation()
offset = (
    App.Placement(base, zero_rot)       # translate by base
    * App.Placement(center, zero_rot)   # translate back to center
    * App.Placement(App.Vector(), rotation)  # rotate about the origin
    * App.Placement(-center, zero_rot)  # move center to origin
)
offset.isSame(direct, 1e-9)  # True
```

To rotate an existing `Placement` in place:

```python
pl.rotate(center=center, axis=App.Vector(1, 1, 1), angle=45)  # degrees
```

`rotate(center, axis, angle)` mutates in place, takes degrees, and by default
composes in the placement's local frame. Pass `comp=True` to get the
`TopoShape.rotate()` convention instead (world frame).

Constructor trap: `Placement(base, axis, angle)` with two vectors and a float
is **position plus a rotation about the object origin**, not the center form.
The center form requires a `Rotation` object as the second argument:
`Placement(base, rotation, center)`.

## 6. Inverses, interpolation, and placement algebra

- Rotations and placements name their inverse differently:
  `rot.inverted()` (or in-place `rot.invert()`), but `pl.inverse()` — there is
  no `Placement.inverted()`.
- `pl.inverse()` maps global coordinates back into the object's local system:
  `pl.multVec(local)` and `pl.inverse().multVec(global)` are inverse
  operations. The same trick re-expresses a transform in another frame:
  `other_frame.inverse() * pl * other_frame`.
- Interpolation and fractional powers: `rot.slerp(other, t)` for rotations;
  `pl.slerp(other, t)` (independent rotation and translation), `pl.sclerp(other, t)`
  (screw-linear, along a helical path — the right choice for continuous
  motion), and `pl.pow(t)` / `pl ** t`.
- Solve for an unknown intermediate placement instead of guessing: for a
  nested chain `global = pl0 * pl1 * tail` (with `tail = pl2 * pl3 * pl4`),
  the `pl1` that achieves a desired global placement `gpl` is

```python
tail = pl2 * pl3 * pl4
pl1_new = pl0.inverse() * gpl * tail.inverse()
```

  Set the result inside a transaction (see `references/events-and-lifecycle.md`)
  and recompute once at the end.

## 7. Common mistakes

- Passing radians to `App.Rotation(axis, angle)` or `pl.rotate()` — those take
  degrees. `rot.Angle` and `Vector.getAngle()` return radians; `rot.Yaw`,
  `rot.Pitch`, and `rot.Roll` are degrees.
- Mutating `obj.Placement` in place and expecting the object to move — the
  property read is a detached copy; assign back.
- Assigning `Placement` on an object with the Attach extension — attachment
  drives `Placement`, so the assignment has no effect; edit
  `AttachmentOffset` instead.
- Calling `pl.inverted()` (does not exist) or `rot.inverse()` (does not
  exist); the methods are `Placement.inverse()` and `Rotation.inverted()`.
- Comparing rotations with `==` or without a tolerance — use
  `isSame(other, tol)`; axis/angle fields are not canonical.
- Reading `a * b` as "`a` applied first" — `b` applies first.
- Mixing up the two three-argument `Placement` constructors:
  `(base, axis, angle)` rotates about the origin, `(base, rotation, center)`
  rotates about `center`.
- Passing a zero-length axis — it does not raise; FreeCAD silently uses a
  fallback axis.
- Expecting `Rotation(vec_from, vec_to)` to fully determine orientation — the
  spin around `vec_to` is free; use the axes form for full control.
- Composing rotations in different coordinate systems, or rotating about a
  body axis by pre-multiplying instead of post-multiplying.
- Hand-rolling global-placement chains across links and containers — use
  `getGlobalPlacementOf()` and `positionBySupport()` (see
  `references/freecad-api-map.md` and `references/document-objects.md`).
