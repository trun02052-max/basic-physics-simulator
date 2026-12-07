# Basic Physics Simulator

A collection of interactive browser-based physics simulations covering Newton’s laws, circular motion, and cyclotron particle acceleration.

The project is built with plain HTML, CSS, and JavaScript—there are no frameworks, build tools, or runtime dependencies.

**[Open the simulator](https://trun02052-max.github.io/basic-physics-simulator/)**

## Simulations

### Newton’s Laws

The Newton’s laws simulator explores three models:

- **Law I — Inertia:** Observe motion on floors with adjustable friction.
- **Law II — F = ma:** Adjust mass and forces, apply force by dragging the block, and inspect free-body quantities.
- **Law III — Action–Reaction:** Compare unequal-mass bodies in one-dimensional collisions and adjust restitution.

It includes live force, acceleration, velocity, momentum, energy, and graph readouts.

### Circular Motion

The circular-motion simulator covers four physical situations:

- Tethered motion with tension
- A vehicle on a flat circular road
- Motion on a banked road
- A frictionless vertical loop

It supports adjustable mass, speed, radius, gravity, friction, bank angle, force/velocity vectors, target circles, tangents, and inward-force cutoff.

### Cyclotron

The cyclotron simulator demonstrates charged-particle acceleration with:

- Protons, deuterons, alpha particles, electrons, and custom particles
- Adjustable magnetic field, RF voltage, and frequency
- Magnetic polarity and dee radius controls
- Beam radius and kinetic-energy graphs
- Particle trajectories and gap-field visualization
- Resonance, detuning, and extraction demonstrations

The model is intentionally classical and non-relativistic.

## Running locally

No installation is required.

1. Clone the repository:

   ```bash
   git clone https://github.com/trun02052-max/basic-physics-simulator.git
   cd basic-physics-simulator
   ```

2. Start a local server:

   ```bash
   python -m http.server 8000
   ```

3. Open <http://localhost:8000/index.html>.

Each page can also be opened directly in a modern browser, although using a local server is recommended.

## Pages

| Page | Topic |
| --- | --- |
| [`index.html`](index.html) | Newton’s laws: inertia, force and acceleration, and action–reaction |
| [`circular.html`](circular.html) | Circular motion and centripetal force |
| [`cyclotron.html`](cyclotron.html) | Classical cyclotron and RF acceleration |

The navigation headers link all three pages together.

## Controls

- Use the sliders to change physical parameters.
- Use the transport buttons to pause, resume, or reset a simulation.
- Toggle stage options to show or hide vectors, labels, trails, and guides.
- Select `?` beside a term to open an inline explanation.
- In Newton’s **F = ma** mode, drag the block to apply a custom force.

## Technology

- HTML5
- CSS3
- JavaScript
- HTML Canvas 2D API

The project is responsive and includes layouts for narrower and mobile-sized screens.

## Model limitations

These tools are educational visualizations, not engineering-grade physics solvers. They use simplified models and may exclude effects such as:

- Three-dimensional particle dynamics
- Relativistic particle motion
- Detailed field, fringe, and magnet geometry
- Frictional heating and microscopic material behavior
- Full realistic collision and contact modeling

The cyclotron page contains an explicit set of classical-model assumptions and explains when the relativistic model becomes necessary.

## License

This project is licensed under the [MIT License](LICENSE).
