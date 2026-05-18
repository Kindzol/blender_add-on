# 3D Curve Toolkit - Blender Add-on

A custom Blender add-on for fast, intuitive generation and customization of 3D curves - built to fill the gap where Blender's native curve tools fall short.

---

## Motivation

Modeling objects that rely on precise curves - handles, pipes, wires - can be frustrating with Blender's built-in tools. They're powerful, but often unintuitive for quick, parametric workflows. **3D Curve Toolkit** was created to fix that: a focused panel that lets you generate, tweak, and convert curves without fighting the interface.

---

## Features

- **4 curve shape types:**
  - `U-shape`
  - `C-shape`
  - `S-shape`
  - `P-shape` *(pipe bend)*

- **Adjustable parameters** - height, width, and thickness, all editable directly from the panel

- **Reset Parameters** - restore defaults for the current shape without switching curve type

- **Built-in presets** for common use cases:
  - Pipe bends: **90°, 60°, 45°, 30°**
  - Thin S-shaped wire

- **Convert to Mesh** - turn any generated curve into an editable mesh for further modeling

---

## Interface

The add-on lives inside Blender's **3D View** sidebar (N-panel).

---

## Usage

1. Open the **3D View** and press `N` to open the sidebar
2. Find the **3D Curve Toolkit** tab
3. Select a curve shape (U / C / S / P)
4. Adjust parameters as needed
5. Optionally apply a **preset** for instant results
6. Use **Convert to Mesh** when you're ready to move to poly modeling

---

## Built With

- [Python](https://www.python.org/) - add-on scripting language
- [Blender API (bpy)](https://docs.blender.org/api/current/) - Blender's Python interface

---

