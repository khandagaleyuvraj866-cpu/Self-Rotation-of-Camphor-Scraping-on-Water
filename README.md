# Self-Rotation of a Camphor Scraping on Water

**A study of self-propelled motion, the Marangoni effect, video-tracking analysis, and a Langevin simulation.**

## Project overview

A small piece of camphor placed on a clean water surface can move without being pushed from outside. Camphor dissolves and spreads at the air–water interface, reducing the local surface tension. If the camphor is distributed unevenly around the particle, a surface-tension gradient develops. This produces motion through the **Marangoni effect**.

If the camphor release and particle shape are asymmetric, the surface-tension forces can also produce a torque. The particle may then move while its direction of travel continuously turns, producing circular or looping paths.

This project investigates that self-generated motion using three video recordings of individual camphor scrapings, position tracking with Tracker 6.3.3, numerical analysis in Python, and a Langevin-style model implemented in Blender.

## Why is this project important?

The experiment is a small-scale and accessible way to study several important ideas in physics:

1. **Non-equilibrium physics:** The camphor particle continuously releases chemical material and converts the available chemical free energy into motion. The system is therefore not in thermodynamic equilibrium.
2. **The Marangoni effect and interfacial fluid mechanics:** It demonstrates how a surface-tension gradient can create fluid motion and propel an object floating at an interface.
3. **Spontaneous symmetry breaking:** Even without an external directional push, an asymmetric particle can develop a preferred direction of rotation. This connects the experiment to a wider concept found in many areas of physics.
4. **Self-propelled or active matter:** The particle generates its own propulsion instead of being moved by an external motor or applied force. Studying this behaviour helps us understand simple examples of active matter.
5. **Connection between experiment and mathematical modelling:** Video tracking gives measurable trajectories, while equations and simulations help explain how force, torque, friction, and noise influence the motion.

### Why study it?

Studying this phenomenon helps us understand how motion can emerge from local interactions at a liquid surface. It provides a practical connection between surface tension, fluid mechanics, chemical processes, rotational dynamics, data analysis, and computational physics.

The underlying ideas are also relevant to broader research on active matter, interfacial transport, and microscale fluid systems. These are scientific connections and possible areas of relevance; this project does **not** demonstrate a working microrobot or a practical transport device.

## Objectives

- Observe the spontaneous motion of small camphor scrapings on water.
- Record and track the particle trajectories from video.
- Estimate particle size and mass.
- Measure translational speed, turning rate, and local turning radius.
- Compare clockwise and counter-clockwise motion between different runs.
- Understand the role of surface-tension gradients and asymmetric force/torque.
- Explore the motion using a Langevin-style numerical model in Blender.
- Compare the model's qualitative behaviour with the experimental observations.

## Physical principle

Camphor lowers the surface tension of water where it spreads. Let the surface tension be represented by `γ(c)`, where `c` is the surface concentration of camphor. The project uses the relationship:

`dγ/dc < 0`

A difference in camphor concentration around the particle creates a surface-tension difference. The resulting Marangoni force drives the particle toward the region of higher surface tension.

When the force distribution is asymmetric, it can also produce a torque. In the simplified model, translation and rotation are represented by:

- `m dv/dt = F(c) − ηv + noise`
- `I dω/dt = N(c) − ηᵣω + noise`

Here, `m` is particle mass, `I` is moment of inertia, `F` is the driving force, `N` is torque, `η` and `ηᵣ` are translational and rotational friction coefficients, and the noise terms represent fluctuations.

For the simplified steady-motion case discussed in the report, the turning radius is:

`R = fηᵣ / (ηN)`

This relation is a model result under simplifying assumptions, not a universal formula for every observed trajectory.

## Experimental method

Three videos of individual camphor scrapings moving on water were recorded at 30 frames per second. The particle position was marked frame by frame using Tracker 6.3.3. A calibration scale was used to convert pixel positions into physical distances.

The particle masses were estimated from measured radii by assuming spherical particles with a density of 990 kg/m³. The tracked coordinates were then analysed in Python to estimate speed, angular motion, and turning behaviour.

### Experimental runs

| Run | Particle radius | Estimated mass | Video duration |
|---|---:|---:|---:|
| A | 79 µm | 2.04 µg | 5.0 s |
| B | 88 µm | 2.83 µg | 9.0 s |
| C | 98 µm | 3.91 µg | 7.0 s |

## Main observations and results

The report found that all three particles maintained one preferred sense of turning for almost the entire recording:

| Quantity | Run A | Run B | Run C |
|---|---:|---:|---:|
| Mean speed | 3.1 mm/s | 17.3 mm/s | 17.9 mm/s |
| Sense of turning | Counter-clockwise | Counter-clockwise | Clockwise |
| Time turning in that sense | 99% | 97% | 100% |
| Median absolute turning rate | 2.0 rad/s | 6.3 rad/s | 10.7 rad/s |
| Median local turning radius | 1.6 mm | 2.6 mm | 1.4 mm |

The tracks were not identical. Run A followed a nearly circular path, while Runs B and C showed smaller loops connected by longer arcs. This indicates that the motion can include both revolution-like and translation-like periods.

**Important measurement note:** The video analysis tracks the particle's position. Therefore, the measured angular rate describes the changing direction of travel (the heading of the velocity vector), not the physical spin of the camphor particle about its own axis. Measuring that spin would require visible orientation markers or a higher-resolution view.

The results are based on only three runs. They show the behaviour of these recorded particles and should not be treated as a statistical study of all camphor particles.

## Numerical modelling

The accompanying Blender files contain Python scripts that simulate particle translation and rotation using a Langevin-style model with force, torque, friction, and random fluctuations.

The simulations show, qualitatively:

- A preferred rotation direction when the torque has a fixed sign.
- Circular motion in the simplified steady case.
- Changes in trajectory when friction parameters are varied.
- Wandering or irregular paths when noise is included.

The model reproduces some key qualitative features, but it does not explicitly calculate the evolving camphor concentration field on the water surface. It therefore cannot fully predict the intermittent changes between looping and translation seen in the videos.

The technical report also discusses a numerical-stability issue in some explicit-Euler simulation settings and explains how reducing the time step or using a more stable update can address it.

## Repository structure

```text
Self-Rotation-of-Camphor-Scraping-on-Water/
│
├── README.md
│
├── report/
│   ├── Camphor_Self_Rotation_Report.pdf
│   └── Camphor_Self_Rotation_Report.docx
│
├── figures/
│   └── PNG figures used in the report
│
├── data/
│   ├── tracked trajectory CSV files
│   ├── summary.csv
│   └── heading_summary.csv
│
├── analysis/
│   └── analyze_camphor.py
│
└── source/
    ├── videos/
    ├── tracker/
    ├── blender/
    └── calculations/
```

## Files and how to use them

- **`report/`** — Read the PDF report for the full explanation, equations, figures, results, and references. The DOCX version is provided for editing.
- **`figures/`** — Contains the figures used in the report.
- **`data/`** — Contains tracked trajectory data and summary tables in CSV format. These can be opened in spreadsheet software or analysed using Python.
- **`analysis/`** — Contains the Python analysis script.
- **`source/videos/`** — Original experimental video recordings.
- **`source/tracker/`** — Tracker project files containing the position-tracking data.
- **`source/blender/`** — Blender simulation files.
- **`source/calculations/`** — Documents containing particle mass calculations.

## Reproducing the Python analysis

The analysis script expects the repository's original Tracker files and videos to remain in the folder structure shown above.

1. Install Python 3.
2. Install the required Python packages:

   ```bash
   python -m pip install numpy matplotlib
   ```

3. Install **FFmpeg** and make sure the `ffmpeg` command is available from your terminal.
4. Open a terminal in the repository's `analysis/` folder.
5. Run:

   ```bash
   python analyze_camphor.py
   ```

The script reads the Tracker files and videos, performs the analysis, and writes trajectory CSV files and figures into the `data/` and `figures/` folders. Keep the original folder names and source files in place.

## Limitations and future work

- Only three experimental runs are included. More repetitions are needed for stronger statistical conclusions.
- Particle mass is estimated using a spherical-particle assumption; real scrapings may have irregular shapes.
- The position-tracking method measures the direction of travel, not the particle's own-axis spin.
- The simplified simulation does not explicitly model the time-dependent camphor concentration field.
- More controlled experiments are needed to study how particle shape, size, mass, water conditions, and camphor release affect the motion.

Possible future improvements include recording more particles, improving spatial and temporal resolution, adding orientation markers, controlling water temperature and surface cleanliness, and extending the simulation to include the camphor concentration field.

## References

1. Nakata, S., Iguchi, Y., Ose, S., Kuboyama, M., Ishii, T., and Yoshikawa, K. “Self-rotation of a camphor scraping on water: new insight into the old problem.” *Langmuir*, 13, 4454–4458 (1997). https://doi.org/10.1021/la970196p
2. Nakata, S. and Hayashima, Y. “Spontaneous dancing of a camphor scraping.” *Journal of the Chemical Society, Faraday Transactions*, 94, 3655–3658 (1998). https://doi.org/10.1039/A806281A
3. Rayleigh, Lord. “Measurements of the amount of oil necessary in order to check the motions of camphor upon water.” *Proceedings of the Royal Society of London*, 47, 364–367 (1890).
4. Hayashima, Y., Nagayama, M., and Nakata, S. “A mathematical model for the spontaneous motion of a camphor particle.” *The Journal of Physical Chemistry B*, 105, 5353 (2001).
5. Tracker video analysis and modelling tool, version 6.3.3, Open Source Physics.

---

**Project note:** The experimental measurements, analysis, and simulations described here are documented in the accompanying technical report and project files. Please refer to the report for the full methodology, figures, equations, and detailed discussion.
