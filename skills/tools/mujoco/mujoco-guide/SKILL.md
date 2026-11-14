---
name: mujoco-guide
description: Build physics simulations with a fast, general-purpose physics engine — models in MJCF XML, simulation in Python or C, rendering and interactive viewing. Use when the user wants robotics, control, or physics simulation, or a skill that teaches an agent to work with physics models.
---

> **Guide — not the original project.** This file is an original guide written for this collection. It explains the upstream project named in the Skills catalog and links to it; it is not the upstream project's own skill, and no upstream files were copied into it.

# MuJoCo Guide

A guide to working with MuJoCo, a general-purpose physics engine for
robotics, biomechanics, graphics, and control research. It is fast,
accurate, and scriptable — and it has a particular way of thinking about
models that is worth learning before writing any code.

## 1 — How MuJoCo thinks

- **A model is an XML file (MJCF).** Bodies, joints, geometries,
  actuators, sensors, and contacts are all declared in one file. The
  simulation reads the file; the code drives the simulation.
- **Bodies form a tree.** Each body has a joint to its parent. If the
  tree does not match the mechanism you imagine, the simulation will not
  match either — check the tree first.
- **Contacts are geometry, not logic.** Two bodies interact when their
  geoms touch, according to the contact parameters. Most "the robot falls
  through the floor" bugs are a missing or misplaced geom.
- **Control is an input, not part of the model.** The simulation steps
  forward with whatever control signal you give it; controllers live in
  your code, not in the XML.

## 2 — First simulation (Python)

1. Write a minimal MJCF model: a ground plane, one body with a free or
   hinge joint, gravity on.
2. Load it, step it forward in a loop, and print the body's position.
3. Open the interactive viewer and watch the same model — what you see
   should match what the numbers said. If it does not, the model is
   wrong, not the viewer.
4. Only then add actuators, sensors, and contacts, one at a time.

## 3 — Common model patterns

- **Robot arms:** a chain of bodies with hinge joints, an actuator per
  joint, and a site at the end effector for measurement.
- **Legged robots:** bodies with contact geoms on the feet, friction
  parameters set deliberately, and a flat ground with the right size.
- **Deformable objects:** soft bodies need their own setup (flex or
  elasticity); do not fake them with many small rigid bodies unless you
  have a reason.
- **Rendering and recording:** use the off-screen renderer for videos and
  screenshots; keep the viewer for debugging.

## 4 — Debugging a model

- The model does not load → the XML is invalid; the error message names
  the element.
- The body flies away or explodes → a joint limit, a contact, or an
  inertia is wrong. Halve the time step; if it stabilises, it is a
  numerical problem, not a logic problem.
- The robot does nothing → the actuator is not connected to the joint you
  think it is, or the control signal is zero.
- Contacts behave oddly → visualise the contact geoms; the contact
  geometry is usually not what you assumed.

## 5 — Working with the bundled skills

The project ships skill definitions for common tasks (Python, rendering,
spec editing, GUI, studio). Treat them as the reference for how the
maintainers expect an agent to work with MuJoCo, and follow their
conventions for model files and scripts.

## Rules

- Keep the model file as the single source of truth for the mechanism;
  do not hide mechanism details in code.
- Version the model file alongside the code that uses it.
- Check the project's current documentation for installation — native
  dependencies and Python bindings change between versions.
- Never present a simulation result as a real-world measurement without
  saying it is simulated and what was assumed.
