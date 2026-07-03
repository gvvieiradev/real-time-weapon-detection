# Real‑time Weapon Detection for Surveillance Cameras

[![Poster Preview](/imgs/poster-preview.png)](poster.pdf)

The full [report](docs/report.pdf) and [poster](docs/poster.pdf) are available within the repository. Model weights and runnable files will be available very soon.

## Abstract

Real-time weapon detection in surveillance environments presents a critical challenge for public safety systems, particularly in high-density spaces such as public transportation networks. In this work, we present a multi-class weapon detection system built on YOLOv26s, trained to identify knives, pistols, rifles, and grenades, alongside two isolating classes introduced to mitigate systematic false positives. Our dataset was constructed through an iterative curation pipeline spanning four versions, combining SAM assisted relabelling, custom copy-paste augmentation, and targeted grenade oversampling to address class imbalance and spatial bias. We demonstrate that a two-stage training strategy — general pretraining on Dataset 3 followed by fine-tuning on the oversampled Dataset 4 — yields the best overall performance, achieving a test mAP@50 of 0.936, mAP@50-95 of 0.796, and a recall of 0.872, outperforming single-stage training on all metrics. Qualitative evaluation on external CCTV footage suggests that copy-paste augmentation alleviates the spatial blind spot caused by centre-biased annotation distributions. Grenades remain the most challenging class due to their compact size and tendency to blend with background objects, representing the primary limitation of the current system and a direction for future work. Overall, the results demonstrate that the trained model meets the requirements of a real-time, multiclass weapon detection framework suitable for deployment in public surveillance infrastructure.

## Pipeline

![Pipeline](/imgs/methodology.png)

## Requirements

Python 3 alongside the `ultralytics` module.

## Usage

The final dataset used is compressed within the `dataset` folder. The best model weights are also available at `weights`. Simply run the `testModel.py` file, replacing the weight path with your desired weights. Test images should be left in the `images` directory.

## Limitations and Future Work

Pistols and rifles exhibit significant visual overlap in certain orientations, particularly when partially occluded or captured at distance, making inter-class discrimination inherently challenging. False-positives, although undermined given the scope of the project (missing a weapon is costlier than a false alarm) are still highly prevalent and a reason for concern. The scarcity of publicly available, annotated real-world CCTV footage continues to be a fundamental constraint for this class of problem, and future work should explore synthetic data generation pipelines as a scalable alternative - solving both stated limitations.
