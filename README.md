# SCNP 120 Midterm 2 App: User Guide

The SCNP 120 Midterm 2 app puts the course notes and a set of physics solvers for Midterm 2 on
your TI-84 Plus CE. It covers chapters 6 to 10: work and kinetic energy, potential energy and
conservation of energy, impulse and momentum and collisions, rotation of rigid bodies, torque
and angular momentum, plus static equilibrium.

The app has three kinds of things in it:

- **Notes:** the key ideas of each chapter, page by page (signs of work, the work-energy
  theorem, collision types, rolling, the strategies from the review slides, and more).
- **Solvers:** small calculators that ask for the values in a problem and show the answer,
  such as W = F d cosθ, a full energy balance, a 2D collision, or a pulley with a massive wheel.
- **Reference sheets:** the course's two-page formula sheet (chapters 6 to 10), the formulas
  that are not on it, a rotation against linear table, moments of inertia, constants and a
  "which method?" guide.

Use the solvers to check your own work. A solver only knows what you type in, and it shows
answers rounded to 4 significant figures.

## Contents

1. [Start and quit](#1-start-and-quit)
2. [If it seems stuck](#2-if-it-seems-stuck)
3. [Getting around](#3-getting-around)
4. [Typing in values](#4-typing-in-values)
5. [Reading results](#5-reading-results)
6. [What's where](#6-whats-where)
7. [Chapter by chapter](#7-chapter-by-chapter)
    - [CH6 Work and energy](#ch6-work-and-energy) · [CH7 Energy conservation](#ch7-energy-conservation) ·
      [CH8 Momentum](#ch8-momentum) · [CH9 Rotation](#ch9-rotation) ·
      [CH10 Torque, I, α](#ch10-torque-i-α) · [CH10 L and statics](#ch10-l-and-statics) ·
      [Tools and vectors](#tools-and-vectors) · [Reference sheets](#reference-sheets)
8. [What it changes on your calculator](#8-what-it-changes-on-your-calculator)
9. [Limits](#9-limits)
10. [Troubleshooting](#10-troubleshooting)
11. [Setup: loading the app](#11-setup-loading-the-app)

## 1. Start and quit

### Start the app

Press **PRGM**, choose **PHYSMT2**, and press **ENTER** twice.

The main menu **SCNP 120 MIDTERM 2** appears. The other programs in the list (the ones that
start with `PQ`) are parts of the app. PHYSMT2 runs them for you; don't start them yourself.

### Quit

Choose **QUIT** at the bottom of the main menu. The screen shows `SCNP MT2 CLOSED.` and the app
deletes the temporary lists it made. The calculator stays in **Degree** mode (see
[section 8](#8-what-it-changes-on-your-calculator)).

### Exams

Press-to-Test (exam mode) turns off all programs, so the app can't be used during an exam that
requires it.

## 2. If it seems stuck

The app is written in TI-BASIC, the calculator's own built-in programming language, so it
runs inside the calculator's operating system rather than as separate machine code. That
means you can always stop it:

**If it ever seems stuck, press ON.** The calculator stops the app and shows a short menu;
choose **1: Quit**. You never need the reset button on the back.

Before you press ON, check whether it's just working:

- While the app is calculating, the calculator's busy indicator moves in the status bar at the
  top of the screen. Checking a value takes a moment; wait for the indicator to stop.
- Keys you press while it's working are thrown away on purpose, so an extra ENTER can't skip
  past an answer. Press the key again once the screen is ready.

Pressing ON doesn't lose anything you need: start the app again and pick up where you were.

## 3. Getting around

The main menu has one item per chapter, followed by the tools you'll use across chapters:

| # | Item | What's in it |
|---|---|---|
| 1 | CH6 WORK & ENERGY | W = Fd cosθ, work-energy, friction with an angled pull, springs, power, varying forces |
| 2 | CH7 ENERGY CONSERV. | the full energy balance, incline with friction, pendulum, vertical loop |
| 3 | CH8 MOMENTUM | impulse, 1D and 2D collisions, recoil, ballistic pendulum, stick-then-slide or spring |
| 4 | CH9 ROTATION KINEM. | constant-α solver, averages, s = rθ and v = rw, accelerations, rpm conversions |
| 5 | CH10 TORQUE, I, α | torque, moment of inertia, Στ = Iα, rotational energy, rolling, pulleys |
| 6 | CH10 L & STATICS | angular momentum, conservation of L, particle hits a body, static equilibrium |
| 7 | TOOLS & VECTORS | vector tools, linear constant-acceleration solver, quadratic, unit converter, set g |
| 8 | REFERENCE SHEETS | the formula sheet and other cheat sheets |
| 9 | QUIT | leaves the app |

Each chapter menu starts with **NOTES** (when it has them), then that chapter's solvers, and
ends with **◄BACK**.

### Keys

| To do this | Press |
|---|---|
| Pick a menu item | its number, or the arrows and **ENTER** |
| Go back one menu | the **◄BACK** item. Shortcut: **up** jumps to the last item, then **ENTER** |
| Answer a prompt | type the value and press **ENTER** |
| Give the unknown | type **.** (a decimal point) and press **ENTER** |
| Leave a results screen | any key (`[ENTER]` in the bottom corner means it's waiting) |
| Notes: next page | **ENTER**, **down** or **right** |
| Notes: previous page | **up** or **left** |
| Notes: leave | **CLEAR**, or go to the next page from the last one |
| Stop the app at any time | **ON**, then **1: Quit** |

### Notes pages

A notes topic is one or more pages. The page number shows in the top right corner, for
example `2/3`.

## 4. Typing in values

Every prompt checks what you type before it's used. If something is off, you get a short
message such as `NOT A NUMBER. USE 0-9 . E` and the same prompt again; a typo never ends in an
error screen.

| What | How |
|---|---|
| Numbers | `12`, `0.5`, `.5` |
| Negative | the (-) key or the minus key: `-3.5` |
| Scientific notation | **2nd** **,** (EE) or the letter E: `6.02E23`, `3.7E-19`. 1 or 2 digits after the E |
| Simple math | `25+273`, `2*3.5`, `120/40` (only `+ - * /`, no parentheses) |
| Size | 1E-15 to 1E15 (or 0) |
| Angles | in degrees (the app sets Degree mode). Prompts say the allowed range, for example `θ (DEG)=` takes 0 to 180 |
| Radians | only where the prompt says rad (Δθ, w, α, s = rθ) |

Some prompts only accept certain values (a mass must be more than 0, a coefficient of
friction can't be negative, e is 0 to 1). A short message tells you which.

### The unknown

Most solvers are **one equation with any unknown**. Fill in everything you know and type
**.** (just a decimal point, then **ENTER**) at the value you want. The app solves for it and shows all
the values. Exactly one value must be the unknown; if you give none or two, it tells you and
asks again. (The constant-acceleration solvers take **two** unknowns and say so.)

Where a prompt says `0 IF NOT USED` or `0 = NO SPRING`, type `0` when that part doesn't apply.

### Letters on the calculator

The calculator's character set has no lowercase omega or phi, so:

- `w` means ω (angular speed, rad/s)
- `θ` means any angle (the course sheet writes φ for the same thing)
- `α` is alpha (angular acceleration), `τ` is torque, `Δ` is "change in"

## 5. Reading results

A results screen lists each value with its label and units, for example `W (J)=15`. If more
than 8 rows are needed, the screen says `(MORE)` in the title and the rest follows after a key
press. Press any key to leave a results screen.

- Values are rounded to **4 significant figures**.
- Numbers outside about 0.001 to 1E10 appear in scientific notation, for example
  `1.602ᴇ⁻19`. The `⁻` is the minus sign and `ᴇ` is the EE key.
- A solver that can have two answers (a square root with ± in it) shows **SOLUTION #=1** and
  then, after a key press, **SOLUTION #=2** when the second one is also possible. Check which
  one makes sense for your problem (a time must be positive, an angle must fit the picture).
- If the values can't work together (an arccos of something over 1, a square root of a
  negative number, a division by zero) you get `NO SOLUTION FOR THESE VALUES. CHECK THEM.`

## 6. What's where

```
SCNP 120 MIDTERM 2
├─ 1 CH6 WORK & ENERGY
│    NOTES (work signs, work-energy, energy or F=ma?, springs, power, varying forces)
│    W=F d cosθ · W FROM COMPONENTS · WORK-ENERGY: ΔK · FRICTION: PUSH/PULL
│    SPRING (F=kx, Us, work xi to xf, k series/parallel)
│    POWER (P=W/Δt, P=F v cosθ) · VARYING FORCE (table, polynomial)
├─ 2 CH7 ENERGY CONSERV.
│    NOTES · ENERGY BALANCE · INCLINE + FRICTION (down, up, find μk)
│    PENDULUM (speed and tension, max angle) · VERTICAL LOOP
├─ 3 CH8 MOMENTUM
│    NOTES · IMPULSE, p=mv (F Δt, J from table, p=mv) · 1D COLLISION (4 kinds)
│    2D COMPLETELY INELASTIC · 2D ELASTIC (B at rest) · RECOIL / EXPLOSION
│    COLLISION THEN... (ballistic pendulum, slide, spring)
├─ 4 CH9 ROTATION KINEM.
│    NOTES · CONSTANT α SOLVER · AVERAGE w AND α · LINEAR vs ANGULAR
│    ALL ACCEL. OF A POINT · CONVERT w, rpm, T, f
├─ 5 CH10 TORQUE, I, α
│    NOTES · TORQUE (τ=rF sinθ, net torque, r x F) · MOMENT OF INERTIA
│    Στ=I α · ROT. ENERGY, W, P · ROLLING DOWN A RAMP · PULLEY / ATWOOD
├─ 6 CH10 L & STATICS
│    NOTES · PARTICLE L · L=I w · CONSERVATION I w · PARTICLE HITS BODY
│    τ=ΔL/Δt · L=r x p (VECTORS) · STATIC EQUILIBRIUM (beam, wall beam, ladder)
├─ 7 TOOLS & VECTORS
│    POLAR / RECT · ADD VECTORS · DOT · CROSS · LINEAR a SOLVER · QUADRATIC
│    UNIT CONVERTER · SET g
├─ 8 REFERENCE SHEETS
│    FORMULAS CH6-7 · FORMULAS CH8 · FORMULAS CH9-10 · ROTATION vs LINEAR
│    I OF COMMON SHAPES · CONSTANTS, UNITS · WHICH METHOD? · HOW TO USE THE APP
└─ 9 QUIT
```

## 7. Chapter by chapter

Each section lists the solvers, what they ask for and what they show. "(any)" means any one
value can be the unknown (type **.** for it).

### CH6 Work and energy

**NOTES:** signs of work, the work-energy theorem, when to use energy or F = ma (PS strategy
6.1), springs (Hooke's law, Us, series and parallel), power, work from a varying force.

#### W=F d cosθ (any)
Asks for `W (J)`, `F (N)`, `d (m)` and `θ (DEG)` (0 to 180), the angle between the force and
the displacement. It also says whether the work is positive (θ < 90), negative (θ > 90) or
zero (θ = 90).

Example: F = 10 N, d = 3 m, θ = 60° gives W = 15 J.

#### W FROM COMPONENTS
Asks for Fx, Fy, Fz and sx, sy, sz (use 0 for unused axes). Shows W = F·s, the magnitudes of F
and s, and the angle between them.

#### WORK-ENERGY: ΔK (any)
Wnet = 1/2 m (vf² - vi²). Asks for `Wnet (J)`, `m (kg)`, `vi` and `vf` (speeds). Shows Ki, Kf,
and whether the object speeds up or slows down.

#### FRICTION: PUSH/PULL
A block pulled or pushed along level ground by a force F at an angle θ above the horizontal
(negative θ means pushing down). Asks for `m`, `F`, `θ`, `μk`, `d` and `vi`. Shows the normal
force N = mg - F sinθ, the friction f = μk N, the work of F, the work of friction, Wnet,
the acceleration, and `vf`. If the block stops first, it shows `STOPS BEFORE d` and the
distance it stops at. If F lifts the block off the surface (N < 0) it says so.

#### SPRING
- **F=k x (any):** `F (N)`, `k (N/m)`, `x (m)`.
- **Us=1/2 k x² (any):** `Us (J)`, `k`, `x`. Also shows F = kx.
- **WORK FROM xi TO xf:** asks for `k`, `xi`, `xf` (from the natural length, + stretch, - squeeze).
  Shows the work done BY the spring, the work done BY YOU, the spring energies, and whether
  the spring work is positive (x shrinks) or negative (x grows).
- **k: SERIES, PARALLEL:** two springs, shows both combinations.

#### POWER
- **P=W/Δt (any):** `P (W)`, `W (J)`, `Δt (s)`. Also shows P in hp and kW.
- **P=F v cosθ (any):** `P (W)`, `F`, `v`, `θ` (0 to 180). Also shows hp.

#### VARYING FORCE
- **TABLE: AREA UNDER F-x:** type the corner points (x, F) of an F-x graph (1 to 12 points,
  x increasing). It adds trapezoids, which is exact for straight segments, and shows the
  work (signed, so area below the axis counts negative) and the average force.
- **F=a+bx+cx²+dx³:** asks for `a`, `b`, `c`, `d` and the limits `x1`, `x2`. Shows W = ∫F dx
  and the average force.

### CH7 Energy conservation

**NOTES:** energy types, the conservation law, PS strategy 7.1, friction and Wother, loops and
pendulums, cautions.

#### ENERGY BALANCE
Ki + Ug,i + Us,i + Wother = Kf + Ug,f + Us,f.
Asks for `m` and `k` (0 if there is no spring), then `vi`, `hi`, `xi`, `vf`, `hf`, `xf` and
`Wother (J)`. Type **.** for the one you want. Use `0` for any term that doesn't apply, and
put the zero of height where you like (h can be negative). Wother is negative for friction
(Wother = -f d) and positive for a push or pull that adds energy.
Shows all seven values and the six energies. Impossible cases (it can't reach that height,
a spring term with k = 0) give `NO SOLUTION`.

Examples: m = 2 kg dropped from rest from 5 m: vf = 9.899 m/s. A 0.5 kg block on a spring
(k = 200 N/m, compressed 0.1 m) launched straight up reaches hf = 0.204 m.

#### INCLINE + FRICTION
- **SLIDE DOWN:** `θ`, `μk`, `d` (distance along the ramp), `vi`. Shows a = g(sinθ - μ cosθ),
  the height dropped and `vf`, or where it stops if friction wins.
- **SLIDE UP:** `θ`, `μk`, `vi` (up the ramp). Shows the deceleration, the distance and height
  reached, the time, and the speed when it comes back (or that it stays, and tanθ to compare
  with μs).
- **FIND μk FROM vf:** `θ`, `d`, `vi`, `vf` (sliding down). Shows μk.

#### PENDULUM
- **SPEED, TENSION:** `m`, `L`, release angle `θ0` (from the vertical, 0 to 180) and the angle `θ`
  where you want the answer (0 is the bottom). Shows height, speed, kinetic energy, the tension
  there and the tension at the bottom.
- **MAX ANGLE FROM v:** `L` and the speed at the bottom. Shows the highest angle, or says it goes
  over the top, and the speed needed for a full circle on a string (√(5gL)).

#### VERTICAL LOOP
A frictionless loop of radius R, released from rest at height h above the bottom. Asks for
`m`, `R`, `h`. Shows the minimum release height 2.5R, the speed and normal force at the bottom,
the speed and normal force at the top, and whether it stays on the track.

### CH8 Momentum

**NOTES:** key equations, conservation of momentum, types of collision, 1D elastic formulas,
2D collisions, PS strategies 8.1 and 8.2, cautions.

#### IMPULSE, p=mv
- **F Δt = m Δv (any):** `F AVG (N)`, `Δt`, `m`, `vi`, `vf`. Also shows the impulse J and Δp.
- **J FROM F vs t TABLE:** corner points (t, F) of an F-t graph, 1 to 12 points. Shows the
  impulse (the area) and the average force.
- **p=mv, K=p²/2m (any):** `p`, `m`, `v`. Also shows K.

#### 1D COLLISION
Velocities are positive to the right. Asks for `mA`, `vA BEFORE`, `mB`, `vB BEFORE`.
- **ELASTIC (e=1)**, **COMPLETELY INELASTIC** (e=0, they stick), or **e GIVEN** (asks for
  e from 0 to 1 first).
- **ONE FINAL v KNOWN:** also asks for `vA AFTER` and finds `vB AFTER`, the restitution e, and
  the kinetic energy lost. It warns `K INCREASES` when the numbers describe an explosion.

Shows both velocities after, the total momentum before and after (equal), the kinetic energy
before and after, the energy lost and the percent lost.

Example: mA = 2 kg at 3 m/s hits mB = 1 kg at rest, elastically: vA = 1 m/s, vB = 4 m/s.

#### 2D COMPLETELY INELASTIC
The bodies stick together. Asks for each body's mass, speed and angle from the +x axis
(counterclockwise, 0 to 360). Shows Vx, Vy, the speed, the direction, and the kinetic energy
before, after and lost.

#### 2D ELASTIC, B AT REST
Body A moves along +x and hits B at rest. Pick which angle you know:
- **θA known** (the angle A leaves at, 0 to 180). It shows **SOLUTION #=1** and, when A is
  heavier than B and there is a second possibility, **SOLUTION #=2**. Each shows `vA AFTER`,
  `vB AFTER` and `θB BELOW` (the angle B leaves at, below the +x axis). If θA is too big for
  that mass ratio you get `NO SOLUTION`.
- **θB known** (0 to 90). One solution: `vB AFTER`, `vA AFTER`, and `θA ABOVE`.

For equal masses the two final directions are 90° apart.

#### RECOIL / EXPLOSION
Two bodies start together at velocity V (0 for at rest) and separate. Asks for `mA`, `mB`,
`V BEFORE`, `vA AFTER`. Shows `vB AFTER`, the total momentum, and the kinetic energy released.

#### COLLISION THEN...
Each is a completely inelastic collision (the bullet or block sticks) followed by motion.
Each is one equation with any unknown, including the masses.
- **BALLISTIC PENDULUM:** `m` bullet, `M` block, `v` bullet, `h RISE`. Also shows the speed after
  and the percent of kinetic energy lost.
- **STICK, THEN SLIDE:** `m`, `M`, `v of m`, `μk`, `d SLID`.
- **STICK, THEN SPRING:** `m`, `M`, `v of m`, `k`, `x MAX`.

### CH9 Rotation

**NOTES:** rotation against linear, the constant-α equations, linear against angular, the parts
of acceleration, units and signs and the right-hand rule, rolling without slipping.

#### CONSTANT α SOLVER
Δθ, wi, wf, α and t are linked by four equations. Give **three** values and type **.** for the
**two** unknowns (any two of the five). Angles in radians. It shows all five values and the
revolutions. When a square root gives two answers (for example wf and t unknown, or wi and t
unknown) it shows each valid one as **SOLUTION #**. `t` must be more than 0.

Example: Δθ = ?, wi = ?, wf = 14 rad/s, α = 3 rad/s², t = 4 s gives wi = 2 rad/s and Δθ = 32 rad.

#### AVERAGE w AND α
`w = Δθ/Δt` (any of Δθ, Δt, w; also shows rpm and revolutions) and `α = Δw/Δt` (any).

#### LINEAR vs ANGULAR (any)
`s=r θ` (θ in radians; also shows degrees), `v=r w` (also shows rpm), `at=r α`,
`arad=w² r`, `arad=v²/r`.

#### ALL ACCEL. OF A POINT
`r`, `w` and `α` give `v`, `at`, `arad`, the total acceleration, the angle between the
acceleration and the radius, and whether the point is speeding up or slowing down.

#### CONVERT w, rpm, T, f
Pick what you know (1 w in rad/s, 2 rpm, 3 f in rev/s, 4 T in s, 5 deg/s), type the value and
optionally a radius `r` (0 skips it). Shows w, rpm, f, T, deg/s and the speed at r.

### CH10 Torque, I, α

**NOTES:** torque, moment of inertia, Στ = Iα, energy and work and power, rolling, pulleys.

#### TORQUE
- **τ=r F sinθ (any):** `τ`, `r`, `F`, `θ` (0 to 180). Also shows the lever arm. When θ is solved
  with arcsin it gives the angle up to 90; 180 - θ also works.
- **NET TORQUE (SUM):** up to 12 forces, each with `r`, `F`, `θ` and whether it turns
  counterclockwise (1) or clockwise (2). Shows the net torque and its direction.
- **τ=r x F (VECTORS):** components of r and F. Shows τx, τy, τz and the magnitude.

#### MOMENT OF INERTIA
- **POINT MASSES:** up to 12 masses with their distances from the axis. Shows I = Σ m r².
- **COMMON SHAPES:** pick 1 hoop, 2 disk or cylinder, 3 hollow cylinder, 4 solid sphere,
  5 thin shell, 6 rod about its center, 7 rod about its end, 8 plate about its center
  (perpendicular axis), 9 plate about an edge. It asks for M and the lengths, and shows I and
  c = I/(M R²) where that applies.
- **PARALLEL AXIS (any):** I = Icm + M d².

#### Στ=I α (any)
`τ NET`, `I`, `α`.

#### ROT. ENERGY, W, P
- **K=1/2 I w² (any):** also shows rpm.
- **W=τ Δθ (any):** also shows revolutions.
- **P=τ w (any):** also shows hp.
- **τ Δθ=ΔK (any):** `τ`, `Δθ`, `I`, `wi`, `wf`. Also shows the net work.

#### ROLLING DOWN A RAMP
From rest, no slipping. Pick the shape (1 hoop, 2 disk or cylinder, 3 solid sphere, 4 thin
shell, 5 your own c) and give the drop `h` and the ramp angle. Shows c = I/(M R²), the speed
of the center, the acceleration, the ramp length, the time, the speed if it slid instead, the
fraction of energy that is rotational, and the least μs needed. Mass and radius do not matter.

#### PULLEY / ATWOOD
`m1` sits on a ramp at angle β (0 is a flat table, 90 hangs straight down) with friction `μk`,
connected over a pulley to a hanging `m2`. The pulley has moment of inertia `I` (0 for a
massless pulley) and radius `R`. Shows the acceleration (m2 descending), the tension on each
side (they differ when the pulley has mass), and the pulley's α. For an Atwood machine use
β = 90 and μ = 0. If a comes out negative, m2 does not fall.

### CH10 L and statics

**NOTES:** angular momentum, conservation of L, PS strategy 10.3, static equilibrium, beams and
ladders.

#### PARTICLE L=m v r sinθ (any)
`L`, `m`, `v`, `r`, `θ` (0 to 180). Also shows the perpendicular distance d = r sinθ (L = m v d).

#### L=I w (any)
Also shows the rotational kinetic energy.

#### CONSERVATION I w (any)
Ii wi = If wf. Also shows Ki, Kf and ΔK.

#### PARTICLE HITS BODY
A particle sticks to a body that rotates about a fixed axis. Asks for the body's `I` and `w`
(0 if at rest), the particle's `m`, `v`, the perpendicular distance `d` from the axis to its line
of motion, and whether it pushes the same way as w (1, counterclockwise) or the other way (2).
Shows the final w, the final I, L, and the kinetic energy before, after and lost.

#### τ=ΔL/Δt (any)
`τ NET`, `Li`, `Lf`, `Δt`.

#### L=r x p (VECTORS)
Asks for r, m and v components. Shows Lx, Ly, Lz and the magnitude.

#### STATIC EQUILIBRIUM
- **BEAM ON 2 SUPPORTS:** beam length and mass, the two support positions (from the left
  end), and up to 4 loads (mass and position). Shows the force at each support. A negative
  force means the beam lifts off that support and tips.
- **WALL BEAM + CABLE:** a horizontal beam hinged at a wall, held by a cable above it that
  makes angle θ with the beam, with a load hanging from it. Shows the cable tension and the
  hinge force (outward and up components and total).
- **LADDER ON A WALL:** smooth wall, rough floor, a person at distance x up the ladder. Shows
  the wall force, the floor's normal force and friction, and the smallest μs that keeps it from
  slipping.

### Tools and vectors

- **POLAR / RECT CONVERT:** (r, θ) to (x, y), or the reverse. Angles in degrees.
- **ADD VECTORS (2D):** up to 8 vectors by magnitude and angle. Shows Rx, Ry, magnitude and angle.
- **DOT PRODUCT, ANGLE:** 3D. Shows A·B, both magnitudes and the angle between them.
- **CROSS PRODUCT A x B:** 3D. Shows Cx, Cy, Cz and the magnitude.
- **LINEAR a SOLVER:** the straight-line twin of the constant-α solver: x, vi, v, a, t with any
  two unknown. Shows each valid solution when there are two.
- **QUADRATIC SOLVER:** a x² + b x + c = 0. Shows both roots, or says there are none.
- **UNIT CONVERTER:** pick a category (length, mass, speed, energy, power, angle, angular
  speed, force), then the unit you have, the unit you want, and the value.
- **SET g (m/s²):** g is 9.8 until you change it here (9.81, 9.80665 and so on). Every solver
  uses it. It goes back to 9.8 the next time you start the app.

### Reference sheets

All pages follow the notes keys (ENTER next, up previous, CLEAR leave).

- **FORMULAS CH6-7, CH8, CH9-10:** the formulas of the course's two-page formula sheet,
  chapter by chapter (the sheet's φ is shown as θ and ω as w). The CH8 sheet also has the
  elastic-collision formulas, restitution and the ballistic pendulum, which are not on the
  sheet.
- **ROTATION vs LINEAR:** each linear quantity next to its rotational partner.
- **I OF COMMON SHAPES:** hoop, disk, hollow cylinder, sphere, shell, rods, plates, parallel axis.
- **CONSTANTS, UNITS:** g, unit conversions, components, a sin, cos, tan table.
- **WHICH METHOD?:** forces, work-energy, energy conservation, impulse, momentum, rotation,
  statics: which law for which kind of question.
- **HOW TO USE THE APP:** the typing rules and notation.

## 8. What it changes on your calculator

- It sets **Normal, Float, Real** and **Degree** mode, and **leaves Degree mode on**. Press
  **MODE** and choose Radian to change it back.
- It overwrites the real variables **A to V, W X Y Z and θ**, and the strings **Str1 to Str9**.
  It doesn't touch Y1 to Y0 or L1 to L6.
- It makes the lists `PQG` (the value of g), `PQO`, `PQI` and `PQU`. **QUIT** deletes them. If you
  leave with ON, **1: Quit**, they stay until you run the app and QUIT, or delete them in
  **2nd** **MEM** **2: Mem Mgmt/Del** **4: List**. They are tiny.
- It takes about 91 KB of RAM for the 21 program files.

## 9. Limits

- Inputs must be 0 or between 1E-15 and 1E15.
- No lowercase omega or phi on the calculator: `w` is ω and `θ` is any angle.
- The 2D elastic solver assumes the target is at rest and the incoming body moves along +x.
- Static equilibrium covers three setups: beam on two supports, hinged beam with cable, ladder
  on a smooth wall.
- A solver gives the magnitude of a speed. Pick the sign (direction) yourself from the problem.
- Sliding friction problems use kinetic friction μk. They don't decide whether something
  starts to move (that needs μs); the ramp solver shows tanθ to compare with μs.
- The solvers use constant g, constant acceleration where they say so, and ideal strings,
  springs and pulleys.

## 10. Troubleshooting

| What you see | What to do |
|---|---|
| `EXACTLY ONE VALUE MUST BE THE UNKNOWN` | You gave no `.` or more than one. Press ENTER and fill the prompts again, typing `.` for exactly one value (two for the constant-acceleration solvers). |
| `NO SOLUTION FOR THESE VALUES` | The numbers can't work together (an impossible height, a square root of a negative, a division by 0). Check the values and units. |
| `NOT ON THE LIST` | At a numbered pick, type one of the listed numbers. |
| A prompt keeps asking again | Read the short message above it: it names the allowed range. |
| The answer looks wrong by a factor | Check units (kg, m, s, N, J), degrees against radians, and the sign of each value. |
| The app seems stuck | Press **ON**, then **1: Quit**, then run **PHYSMT2** again. |
| `ERR:MEMORY` or the files won't send | Free RAM (about 91 KB is needed): delete or archive other programs and apps (see [Setup](#11-setup-loading-the-app)). |
| A program is missing from the PRGM list | Send all 21 `.8xp` files again. |
| Angles come out wrong after the app | The calculator is still in Degree mode: press MODE and pick Radian if you want it back. |

## 11. Setup: loading the app

The app is 21 files: `PHYSMT2` and 20 programs whose names start with `PQ`. Load **all 21**.
They are `.8xp` files for the TI-84 Plus CE (and CE Python Edition). The black and white
TI-84 Plus can't run the app.

### TI-84 Plus CE

1. **Check the free memory.** Press **2nd**, **MEM**, **2: Mem Mgmt/Del**. The app needs about
   91 KB of free RAM, and an empty CE has about 149 KB. If the calculator is too full, delete
   or archive things you don't need. The CHEM 117 app uses about 72 KB, so it and this app
   can't both be in RAM at once: archive one of them (highlight each program in Mem Mgmt/Del
   and press **ENTER**) and unarchive it when you need it. Programs have to be unarchived to
   run.
2. Install **TI Connect CE** (free from Texas Instruments) on a computer.
3. Connect the calculator with its USB cable and open the **Calculator Explorer**.
4. Drag in all 21 `.8xp` files. If asked, send them to **RAM**, not Archive.
5. Press **PRGM** and check that `PHYSMT2` and the 20 `PQ` programs are listed (`PQ10`, `PQ6`,
   `PQ7`, `PQ8`, `PQ9`, `PQAK`, `PQIN`, `PQK`, `PQKN`, `PQKS`, `PQL`, `PQNP`, `PQOP`, `PQPK`,
   `PQR`, `PQREF`, `PQTI`, `PQTZ`, `PQV`, `PQX`). If one is missing, send it again on its own.

### Quick check

Start the app and choose **CH6 WORK & ENERGY**, then **W=F d cosθ (any)**. At `W (J)=` type
`.`, then `10`, `3` and `60`. It should show `W (J)=15`.

For a second check, choose **CH8 MOMENTUM**, **1D COLLISION**, **ELASTIC** and type `2`, `3`,
`1`, `0`. It should show `vA AFTER (m/s)=1` and `vB AFTER (m/s)=4`.
