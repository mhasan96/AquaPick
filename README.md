<div align="center">

# AquaPick
### Vision-Guided Robotic Handling of Deformable Catfish Fillets

**Machine vision · Tracking · Camera-to-robot mapping · Suction manipulation**

[Related SPIE paper](https://doi.org/10.1117/12.3095045) · [Related ASABE paper](https://doi.org/10.13031/aim.202500466) · [Results](#spie-experiments) · [Code availability](#code-availability)

</div>

![Vision-guided conveyor and suction handling workflow](assets/workflow.png)

*Detection, tracking, and robotic suction handling.*

## Overview

AquaPick uses camera images to guide a robot that picks and handles catfish fillets for **individual quick freezing (IQF) preparation**. It detects fillet conditions, tracks their movement on a conveyor, converts image locations into robot coordinates, and selects targets for suction handling.

My contributions include dataset curation, detector evaluation, tracking, coordinate mapping, system integration, and physical validation at Michigan State University as part of a USDA-NIFA-AFRI research project.

**Research status:** ongoing project, with related SPIE and ASABE papers and an AquaPick journal manuscript under review. The figures and detailed results below are from the **SPIE gantry study**. Later delta-arm experiments are described separately.

## How the system works

1. Acquire RGB conveyor images and classify fillet states.
2. Detect **Aggregation, Fold, Unfold, and Unfold-Aggregation**.
3. Maintain object identity and estimate motion using Kalman-filter-based tracking.
4. Map image locations into robot coordinates using the calibrated region of interest and fixed offsets.
5. Predict an interception location and execute a suction-handling action.
6. Review physical outcomes, including vacuum sealing, missed targets, and post-pick geometry changes.

<p align="center">
<img src="assets/experimental-setup.png" width="300" alt="Experimental conveyor, overhead camera, and suction system">
</p>

*Three-axis gantry, conveyor, overhead camera, and suction end-effector.*

## Dataset and detector protocol

| Item | Setting |
| --- | --- |
| Dataset | 3,400 images; 21,424 annotated instances |
| Classes | Four operational fillet states |
| Image split | 2,800 train / 400 validation / 200 test |
| Test annotations | 1,147 instances |
| Models | YOLOv11s, YOLOv12s, YOLOv26s |
| Input size | 640 × 640 |
| Training | AdamW; initial LR 0.001; cosine decay; 100 epochs; batch size 16 |
| Conveyor speed | 14 cm/s in the experimental setup |

## SPIE experiments

The gantry experiments evaluate detection accuracy and physical handling separately.

### Detector comparison

| Model | Precision (%) | Recall (%) | mAP@0.5 (%) | mAP@0.5:0.95 (%) |
| --- | ---: | ---: | ---: | ---: |
| **YOLOv26s** | **87.1** | **86.0** | **90.6** | **85.6** |
| YOLOv11s | 86.0 | 85.4 | 89.8 | 84.9 |
| YOLOv12s | 84.5 | 83.6 | 87.6 | 82.8 |

![Example fillet-state detections on conveyor imagery](assets/detections.png)

*Examples of the four fillet conditions detected on the conveyor.*

### Physical handling

| Trial outcome | Result |
| --- | ---: |
| Final fold-handling success | 44 / 50 = 88.0% |
| Mean fold processing time | 12.02 ± 0.57 s over 49 timed trials |
| Final aggregation-handling success | 39 / 49 definite outcomes = 79.6% |
| First aggregation-attempt success | 43 / 50 = 86.0% |

The 50 logged aggregation trials include one without a definite final Y/N label; the final-success denominator is therefore 49. First-attempt success and final trial success use different definitions and must not be combined.

![Physical suction approach, engagement, and transfer sequence](assets/handling-sequence.png)

*Figure 13: a successful aggregation-handling sequence in the gantry study.*

## Current research direction

The broader AquaPick effort extends toward delta-arm picking, transfer, and reorientation. The updated CV describes physical evaluation on **280 fillets** for the broader project. Those 280 fillets belong to the later experiments; the SPIE fold and aggregation trials above use their own sample counts.

## Limitations

The gantry trials are preliminary laboratory experiments. Wet surfaces, deformability, occlusion, lighting changes, vacuum sealing, and evolving pile geometry affect reliability. Bounding-box centers are not always suitable suction contact points. ROI-based mapping is sensitive to camera and belt movement, and plant-scale performance is not established by the laboratory trials.

## Code availability

**Code will be available upon acceptance of the AquaPick journal paper.** Control software, model weights, and integration details will accompany the release.

## Related work and attribution

- Mehedi Hasan, Yi Jing, Yuzhen Lu, and Wenbo Liu. *Real-time vision-guided catfish fillet recognition and suction handling for automated individual quick freezing preparation*. Related SPIE work, 2026. [DOI](https://doi.org/10.1117/12.3095045). 
- *A Machine Vision System for Online Detection of Catfish Fillets Towards Automated Preparation for Individual Quick Freezing*. ASABE, 2025. [DOI](https://doi.org/10.13031/aim.202500466).
- *AquaPick: Intelligent Vision-Guided Robotic Handling of Deformable Fish Fillets for Automated IQF Processing*. Journal manuscript under review, 2026.

See the [figure overview](assets/README.md) for the workflow and experimental setup.

[Research profile](https://github.com/mhasan96) · [Website](https://sites.google.com/view/i-am-mehedi) · [Contact](mailto:hasanme1@msu.edu)
