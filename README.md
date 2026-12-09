
# Black Hole Simulator 🌌

An educational Python project exploring the physics of black holes through scientific calculations, visualizations, and interactive simulations.

## Features

- Schwarzschild radius calculator
- Photon sphere and ISCO calculations
- Interactive black hole mass dashboard
- Black hole structure visualization
- Simplified gravitational lensing model
- Newtonian star orbit simulation
- Accretion disk visualization and animation
- Orbital energy analysis
- CSV data export

## Photon Trajectory Animation

The following animation illustrates the trajectory of a photon
moving through the gravitational field of a Schwarzschild black hole.

![Photon Trajectory Around a Black Hole](images/light_trajectory.gif)

The simulation uses the Schwarzschild null-geodesic equation
in geometrized units (G = c = M = 1).
![Photon Trajectory Around a Black Hole](images/light_trajectory.gif)


## Mathematical Model

### 1. Schwarzschild Radius

The event horizon radius of a non-rotating black hole is:

\[
r_s = \frac{2GM}{c^2}
\]

### 2. Photon Sphere

The photon sphere radius is:

\[
r_{ph} = \frac{3GM}{c^2} = 1.5r_s
\]

### 3. Innermost Stable Circular Orbit (ISCO)

For a Schwarzschild black hole:

\[
r_{ISCO} = \frac{6GM}{c^2} = 3r_s
\]

### 4. Photon Trajectory

In geometrized units (G = c = 1), the photon trajectory equation is:

\[
\frac{d^2u}{d\phi^2} = -u + 3Mu^2
\]

where:

\[
u = \frac{1}{r}
\]

### 5. Newtonian Orbital Motion

The acceleration of a star in the simplified Newtonian model is:

\[
\vec{a} = -\frac{GM}{r^3}\vec{r}
\]

### 6. Orbital Energy

The specific mechanical energy is:

\[
E = \frac{v^2}{2} - \frac{GM}{r}
\]


## Technologies

- Python
- NumPy
- SciPy
- Matplotlib
- Pandas
- Jupyter Notebook
- ipywidgets

## Installation

Clone this repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd blackhole_simulator
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter:

```bash
jupyter notebook
```

Open `blackhole_simulator.ipynb`.

## Physics Notes

The project uses simplified educational models:

- Schwarzschild geometry for characteristic black hole radii and photon paths.
- Newtonian gravity for the star orbit and orbital energy.
- A simplified brightness model for the accretion disk.

These models are not a full general-relativistic or hydrodynamical simulation.

## Project Structure

```text
blackhole_simulator/
├── blackhole_simulator.ipynb
├── black_hole_data.csv
├── README.md
├── requirements.txt
└── images/
```

## Model Limitations

This project is an educational black hole simulator. It demonstrates selected concepts from classical mechanics and general relativity, but it is not a complete astrophysical simulation.

- **Photon trajectories:** The simulation uses a simplified Schwarzschild geodesic equation in geometrized units.
- **Stellar orbits:** The star orbit and orbital energy calculations use Newtonian gravity, not full general relativity.
- **Accretion disk:** The disk visualization uses a simplified brightness model with an artificial spiral pattern. It does not simulate realistic fluid dynamics, magnetic fields, or relativistic radiation.
- **Black hole model:** The project focuses on a non-rotating, uncharged Schwarzschild black hole.
- **Numerical accuracy:** Results depend on numerical integration settings and visualization assumptions.

The simulator is intended for learning and experimentation, not for making precise astrophysical predictions.


## License

MIT License
