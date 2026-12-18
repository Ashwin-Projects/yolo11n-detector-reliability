**Does a Person Detector Know What It Misses? A Preliminary Study of Confidence Reliability under Corruptions, Fisheye Distortion and Adversarial Attacks**

Preliminary research paper (4 pages): [PDF](report/report.pdf) · [Markdown](report/report.md)

Under synthetic shift, YOLO11n's person recall at confidence ≥ 0.25 falls from 0.656 to as low as 0.059 while precision stays between 0.747 and 0.873, and because a missed person produces no detection, per-detection calibration metrics cannot account for these misses. Under a white-box PGD attack with ε = 4/255, all person detections are removed in 96/96 images.

# YOLO11n Detector Reliability

**Independent research by Ashwin Lakshminarasimhan | VIT**

This project studies the reliability of YOLO11n for person detection
under common image corruptions, synthetic fisheye distortion and
digital adversarial perturbations.

## Research scope

- Evaluated YOLO11n on 500 COCO val2017 images containing people.
- Tested 14 synthetic image-shift conditions.
- Measured recall, precision, calibration and test-time view signals.
- Evaluated a white-box PGD attack on a 100-image subset.
- Compared PGD with a random-noise control.

## Selected findings

- Clean person recall at confidence 0.25 was approximately 65.6%.
- Under severe JPEG compression, recall decreased to approximately 5.9%.
- In the attack subset, PGD (ε = 4/255) suppressed all person
  detections at confidence 0.25 in all 96 images that had at least one
  on the clean image.
- A random-noise control of ±8/255 (twice that PGD budget) suppressed
  them in 0 of those 96 images.

These findings apply to the evaluated model, data and experimental
conditions. They do not establish general robustness across models
or real-world camera systems.

## Repository contents

- `run.py`: experiment entry point.
- `attack.py`: PGD attack implementation.
- `corruptions.py`: image corruption and fisheye transformations.
- `data.py`: COCO data preparation.
- `infer.py`: YOLO inference and prediction caching.
- `metrics.py`: detection metrics and matching.
- `reliability.py`: reliability and test-time view analysis.
- `results/`: selected aggregate outputs and figures.
- `report/`: research report and generated formats.

## Setup

Python 3.12 is recommended.

Create and activate a virtual environment:

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Run experiments

Run a small baseline check:

```bash
python run.py --stage baseline --limit 20
```

Run the full baseline:

```bash
python run.py --stage baseline
```

Run image-shift experiments:

```bash
python run.py --stage shift
```

Run reliability analysis:

```bash
python run.py --stage reliability
```

Run the PGD gradient check:

```bash
python run.py --stage attack --gradcheck 5
```

Run the attack experiment:

```bash
python run.py --stage attack
```

The repository includes `reproduce.bat` and `reproduce.sh` for
running the complete pipeline.

The COCO images and annotations are not included. The data preparation
code downloads the required source data. Model weights are also not
bundled. Follow the applicable terms for each asset.

## Results and report

- [Research report (PDF)](report/report.pdf)
  - The report was built from the research archive (Ashwin-Projects/yolo-reliability-shift-attacks); build_report.py here is kept for reference and needs the archive's results/bins, results/fisheye and the README's "### Runtime on CPU" table to run.
- [Research report (Markdown)](report/report.md)
- [Aggregate results](results/summary.md)
- [Main results table](results/table.csv)

## Limitations

This study uses one detector (YOLO11n), the COCO val2017 person
class, synthetic image corruptions and a digital white-box attack.
The attack is not adaptive to the tested view transformations.
The fisheye distortion is synthetic, not captured from a real
fisheye camera.

The results are preliminary and should be interpreted within
these limits.

## Licensing

The project code is provided under the MIT License in `LICENSE`.
COCO data, model weights and third-party dependencies have their
own terms. They are not relicensed by this repository.
