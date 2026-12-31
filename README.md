# 3D Brownian Motion Simulation (Single Particle)

A lightweight Python script that simulates the 3D Brownian motion of a single particle (modeled as an Iodine atom, `I`) and outputs the trajectory in standard `.xyz` format for visualization in **OVITO**.

## Physics & Overview

The simulation models random thermal motion in three dimensions over discrete time steps. At each step, the particle's displacement along the x, y, and z axes is drawn from a Gaussian (normal) distribution with a mean of `0` and a standard deviation (σ) defined by:

\[\sigma = \sqrt{2 D \Delta t}\]

where:
* D is the diffusion coefficient (`diffusion`)
* Δ t is the time step (`dt`)

## Prerequisites

* **Python 3.x** (uses only built-in `math` and `random` modules—no external packages required)
* **[OVITO](https://ovito.org)** (Open Visualization Tool) to render the `.xyz` trajectory

## Simulation Parameters

You can adjust the simulation behavior by modifying the variables at the top of `brownian_motion_1atom.py`:

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `n_steps` | `100` | Total number of simulation frames/steps |
| `dt` | `0.02` | Time step size (Δ t) |
| `diffusion` | `1.0` | Diffusion coefficient (D) controlling step magnitude |

## Usage

### 1. Run the Simulation & Save Output
Because the script prints coordinates directly to standard output (`stdout`), redirect the output to a `.xyz` file when running it from your terminal:

```bash
python brownian_motion_1atom.py > trajectory.xyz
```

*(If running in Google Colab, copy the console output into a text file and save it with a `.xyz` extension, or modify the script to write directly to a file.)*

### 2. Visualize in OVITO
1. Open **OVITO**.
2. Go to **File > Load File** (or press `Ctrl+I` / `Cmd+I`) and select `trajectory.xyz`.
3. Use the timeline slider or play button at the bottom of the OVITO window to animate the particle's trajectory.
4. *(Optional)* Add a **Generate trajectory lines** modifier (`Add modification > Visualization > Generate trajectory lines`) to trace the full path of the random walk.

## Output Format

The generated `.xyz` file follows the standard multi-frame XYZ structure:
```text
1
comment
I <x_coord> <y_coord> <z_coord>
```
* **Line 1:** Number of atoms (`1`)
* **Line 2:** Comment line (`comment`)
* **Line 3:** Atom species (`I`) followed by its 3D Cartesian coordinates
