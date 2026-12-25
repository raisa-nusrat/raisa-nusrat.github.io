---
permalink: /research/
title: "Research"
author_profile: true
---

My research covers four areas: medical AI, IoT security, reinforcement learning and robotics. My publications come first, followed by a short summary of each project.

## Publications

### Journal Articles

1. **R. Nusrat**, M. R. Rahman, I. J. Riya, and M. Faisal, "Age-Robust Stroke Detection and Paretic-Side Identification Using Nasolabial Fold Asymmetry and Clinical Data," *IEEE Journal of Biomedical and Health Informatics*, under review, 2026.
2. **R. Nusrat** and M. A. Haque, "Device, Protocol and Demographic Confounding in Smartwatch-Based Parkinson's Disease Classification: A Confound-Controlled Re-Analysis of the PADS Dataset," *Computers in Biology and Medicine* (Elsevier), under review, 2026. [[Code]](https://github.com/raisa-nusrat/pads-confounding)
3. **R. Nusrat**, M. S. Raihan, S. M. R. Rahman, H. Saha, and S. S. Ahbab, "A Low-Cost Integrated Motorcycle Theft Detection and Monitoring System Using Arduino, ESP32-CAM, and GSM/GPS Technologies," *Journal of the Electrical and Electronic Engineering Division, Institution of Engineers, Bangladesh (IEB)*, accepted, 2026.

### Conference Papers

1. **R. Nusrat**, "When Scale Flips the Answer: Corridor-Level Deep Reinforcement Learning for Traffic Signal Control on a Simulated Dhaka Arterial," *AABEA 2026 Biennial Convention*; abstract accepted for proceedings, full paper under review.
2. **R. Nusrat**, "Rare-Attack Blindness in Federated Intrusion Detection for the Internet of Medical Things," *14th International Conference on Electrical and Computer Engineering (ICECE 2026)*, BUET, Dhaka, Dec 2026; presented (oral), to appear in *IEEE Xplore*.

### Manuscripts in Preparation

1. **R. Nusrat** et al., "Differentiating stroke from ALS using facial-motion asymmetry on the Toronto NeuroFace dataset."
2. **R. Nusrat**, A. Hamim, M. Fahim, M. J. Hasan, and A. Hasan, "HIVE-R: Bio-inspired and visual odometry based drone for rescue operations in GPS-denied environments."

## Undergraduate Thesis

**A Multimodal Deep Learning Framework for Stroke Detection from Facial Asymmetry and Clinical Data with Explainable AI and External Validation**  
Supervisor: Dr. Mohammad Faisal, Professor, Department of EEE, BUET  
Completed June 2026

Stroke often causes visible facial asymmetry, but recognizing it quickly depends on trained clinical staff. In this two-member thesis, we built a dataset of 117 patients (71 stroke, 46 non-stroke) from hospital records in Dhaka, combining facial images with routine blood test results.

We trained a Siamese network that compares the left and right sides of the face around the nasolabial folds and mouth, alongside a clinical model using laboratory features, and fused the two. The image model reached an AUC of 0.983, and on 15 held-out external patients the fused model achieved 80% accuracy and 88.9% sensitivity.

After the thesis, I expanded the dataset to 181 inpatients for the journal version, now under review at *IEEE JBHI*. In 53 age-matched pairs, seven nasolabial fold asymmetry features reached an AUC of 0.748, while a 28-variable clinical model fell to 0.596, and the fold asymmetry identified the paretic side with an AUC of 0.908.

## Ongoing Clinical Study

**Multimodal Stroke Detection Using Facial Imaging and Blood Biomarker Analysis**  
Principal Investigator: Dr. Mohammad Faisal, Professor, Department of EEE, BUET  
Approved by the BUET Ethical Review Committee (Ref. BUET/ERC/2026/01). Supported by the Basic Research Grant, RISE, BUET. I wrote the study protocol.

## Ongoing Research

**Telling Stroke from ALS Using Facial Motion**  
With Dr. Mohammad Faisal, Professor, Department of EEE, BUET  
Manuscript in preparation

Stroke often weakens one side of the face, while ALS tends to affect both sides. Using videos from the Toronto NeuroFace dataset, I am measuring how the left and right sides of the face move during oro-facial gestures, to tell post-stroke patients apart from people with ALS and healthy controls.

## Wearable Sensing Research

**Confounding in Smartwatch-Based Parkinson's Disease Classification**  
With Dr. Mohammad Ariful Haque, Professor, Department of EEE, BUET  
Under review at *Computers in Biology and Medicine* · [Code](https://github.com/raisa-nusrat/pads-confounding)

Smartwatch studies often report high accuracy for detecting Parkinson's disease. I re-analyzed the public PADS dataset (469 people, a watch on each wrist, 11 tasks) to check what these models really learn. In healthy controls alone, the movement signal predicted the watch model with an AUC of 0.93, and it also carried sex and age. Under full sex, age and device control, Parkinson's vs. other movement disorders fell from an AUC of 0.75 to 0.70, while Parkinson's vs. healthy controls (0.89) and Parkinson's vs. essential tremor (0.90) held. Four tremor markers built on PADS kept their performance on a separate cohort, PD-BioStampRC21 (AUC 0.74).

## Security Research

**Rare-Attack Blindness in Federated Intrusion Detection for the Internet of Medical Things**  
Presented (oral) at ICECE 2026, BUET

I trained an intrusion detection model with federated learning across 20 gateways on the CICIoMT2024 dataset, where each gateway sees very different traffic. Overall accuracy with FedAvg was 98.7%, but the F1-score for rare OS-scan attacks dropped from 0.559 to 0.086. Balanced local sampling recovered 55% of this gap.

## Robotics Research

**HIVE-R: Bio-Inspired Rescue Drone for GPS-Denied Environments**  
Team project, Robotics and Automation course, BUET · Manuscript in preparation (first author)

Floods, earthquakes and building collapses often leave GPS unavailable, which stops conventional rescue drones. HIVE-R borrows the structure of a honeybee colony: several drones search an area and report victim locations to a ground station. Each drone finds its position with camera-IMU visual odometry instead of GPS, and detects people with YOLOv8-Nano trained with fuzzy augmentation for blur, smoke and low light. I led the hardware integration (Pixhawk and Raspberry Pi) and wrote the visual odometry code. See the [project page](/portfolio/01-hive-r/) for figures.

## Reinforcement Learning Research

**Deep Reinforcement Learning for Traffic Signal Control** (independent work)  
Built a five-junction Dhaka corridor in SUMO and trained a shared-policy deep Q-network. Under saturated traffic, it cut arterial delay by 60% and cross-street delay by 41% compared with fixed-time control.
