# Markerless mouse pose estimation with SLEAP

At the University of Toronto’s Okamoto Lab, I trained and applied a single-instance SLEAP model to track body landmarks in mouse videos. I exported the predicted coordinates for behavioural analysis. This work contributed to a poster at the Society for Neuroscience’s Neuroscience 2024 meeting (PSTR430.08).

## Example output

[Original video (MP4)](trial_vids/mouse_trial2.mp4) · [Annotated video (AVI)](output_vids/trial_2_pose_output.h5.avi) · [SLEAP predictions](predictions/trial_2_poses.slp) · [Analysis data (HDF5)](predictions/trial_2_pose_output.h5)

Download the annotated video to inspect how the predicted landmarks follow the mouse across frames. The HDF5 file contains the corresponding numerical output.

## Model and training records

The [model directory](single_instance_n284/) includes the [trained weights](single_instance_n284/best_model.h5), [training configuration](single_instance_n284/training_config.json), [training log](single_instance_n284/training_log.csv) and [validation metrics](single_instance_n284/metrics.val.npz).

## Run inference

From the repository root, use a SLEAP environment compatible with the original Keras `.h5` model. If Git LFS is installed and any downloaded files contain only pointers, run `git lfs pull` first.

```bash
mamba activate sleap
sleap-track -m single_instance_n284 -o predictions/example.slp trial_vids/mouse_trial2.mp4
sleap-convert predictions/example.slp --format h5 -o predictions/example.h5
```

Open `predictions/example.slp` in SLEAP to inspect the predicted poses. Use `predictions/example.h5` for analysis.

## Original Docker workflow

The [Dockerfile](Dockerfile) documents the GPU environment used for inference. It downloads Mambaforge and installs SLEAP without pinning its version. A fresh build may require updating those dependencies.

```bash
docker build -t mouse_sleap .
docker run -it --rm --gpus all -e NVIDIA_DRIVER_CAPABILITIES=all \
  -v "$PWD/predictions:/home/user/predictions" mouse_sleap
```

Run the inference commands above in the container. The mounted directory keeps the predictions on the host after the container exits.
