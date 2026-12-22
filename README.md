![License](https://img.shields.io/badge/license-MIT-blue.svg)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/JafarBanar/vehicle-motion-estimation/blob/main/visualization/kalman_filter_demo.ipynb)

# Vehicle Motion Estimation

C code for estimating 2D and 3D vehicle motion from noisy simulated measurements, with test programs that log to CSV and Python scripts that plot the results.

![Kalman filter demo](demo/kalman_3d_demo.gif)

## What is here

- 2D Kalman filter, state `[x, y, vx, vy]`, with covariance and computed gain (`kalman_filter_2d.c`).
- 3D estimator, state `[x, y, vx, vy, yaw]`, measuring `x, y, yaw`. It uses fixed correction gains, not a computed Kalman gain (`kalman_filter_3d.c`).
- An embedded 2D variant with fixed gain, no dynamic memory and no I/O in the filter (`kalman_filter_2d_embedded.c`). It has not been run on a microcontroller in this repo. Its init function currently fills only the first element of the `A` and `H` matrices, which needs fixing before use.
- A CAN output simulation that packs the 2D state into 16 bytes and prints it (`tests/test_kalman_can_output.c`). No CAN hardware or driver is involved.
- A test program that falls back to the last estimate when a measurement is stuck or jumps (`tests/test_kalman_safety.c`).

## Project structure

```
vehicle-motion-estimation/
├── estimator/             # Filter source and header files
│   └── tests/             # Simulation and test programs
├── simulations/           # Python vehicle and sensor models
├── visualization/         # Python plotting scripts and notebooks
├── demo/                  # Demo GIF and plot
├── output/                # CSV logs from earlier runs
├── docs/                  # Design and safety notes
├── README.md
└── LICENSE
```

## Plot example

![3D estimation plot](demo/kalman_3d_sample.png)

## How to run

Build from the repository root:

```bash
# 3D
gcc estimator/kalman_filter_3d.c estimator/tests/test_kalman_3d.c -o kalman3d
./kalman3d

# 2D (Windows only: the test program uses windows.h)
gcc estimator/kalman_filter_2d.c estimator/tests/test_kalman_filter_2d.c -o kalman2d.exe
```

Plot the 3D output:

```bash
pip install pandas matplotlib
cd visualization
python plot_kf_3d.py
```

## Contributing

Pull requests and forks are welcome, for example better performance, sensor fusion layers or ports to other microcontrollers.

## License

MIT. See [LICENSE](LICENSE).
