# OCELLIMAV-Project (ICRA 2019, DOI 10.1109/ICRA.2019.8794057)

Angular rates (3 axes) from three 10x8 pixel cameras: a CNN-BiGRU network and a geometric baseline. No licence file.

- `models/*.hdf5`: released networks (Keras 2.1.2, Theano, channels first). Input `[n,5,2,8,30]`, frames oldest first; channel 0 is the frame at *t*, channel 1 the one at *t-1*; columns Left, Front, Right.
- `scripts/`: Python 2 test/fine-tune scripts; `ocellimav.py` is a Python 3 rewrite. `fine_tune_testing.py` fails as released (`model` is undefined; the network is in `real_model`). `simulation_testing.py` exists only in the history (`git show 21a917c^:scripts/simulation_testing.py`).
- `geometry_approach/ocelli_optimizer`: ROS 1 node (levmar), reads a text file, prints gyro and estimate. Columns there are Left, Right, Front.
- Synthetic labels need the axis change `(-y, z, -x)`.

## Docker (replication files: `Dockerfile`, `.dockerignore`, `docker/`)
- Build: `docker build --progress=plain -t osrr/robotics-upo__ocellimav-project:demo .`
- Offline demo: `docker run --rm --init --network none osrr/robotics-upo__ocellimav-project:demo`
- Table I / Fig. 7: `docker/fetch_data.sh <data>` then `docker/run_full.sh` in the container (see the Dockerfile header).
- `docker/evaluate.py` holds the corrected evaluation; `docker/criterion.txt` the thresholds, fixed before the first run.
- `ocelliopt_node_zeroed` is the baseline with its uninitialised vector `x` set to zero. No training is run.
