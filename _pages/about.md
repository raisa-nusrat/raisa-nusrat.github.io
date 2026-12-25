---
permalink: /
title: "About Me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am an Electrical and Electronic Engineering graduate from Bangladesh University of Engineering and Technology (BUET) working on **trustworthy multimodal AI for neurological diagnosis**. Building on my undergraduate thesis, I expanded a clinical dataset from hospital records in Dhaka to 181 inpatients and showed that nasolabial fold asymmetry detects stroke independently of age and identifies the paretic side (paper under review at *IEEE Journal of Biomedical and Health Informatics*). I am now leading an ethics-approved clinical study (BUET ERC, Ref. BUET/ERC/2026/01), funded by a RISE Basic Research Grant, that combines facial imaging with blood biomarkers.

With Dr. Mohammad Ariful Haque, I re-analyzed a public smartwatch dataset for Parkinson's disease. I showed that the movement signal also reveals the watch model, sex and age, and measured how much disease signal remains when these are controlled (paper under review at *Computers in Biology and Medicine*). I am also using facial movement videos from the Toronto NeuroFace dataset to tell stroke apart from ALS.

**I am seeking a PhD position starting Fall 2027.**

## News

- **Dec 2026:** Presented "Rare-Attack Blindness in Federated Intrusion Detection for the Internet of Medical Things" (oral) at ICECE 2026, BUET; to appear in *IEEE Xplore*.
- **Dec 2026:** "Device, Protocol and Demographic Confounding in Smartwatch-Based Parkinson's Disease Classification: A Confound-Controlled Re-Analysis of the PADS Dataset" (with Dr. Mohammad Ariful Haque) submitted to *Computers in Biology and Medicine*; under review. [Code](https://github.com/raisa-nusrat/pads-confounding)
- **Dec 2026:** Began work on telling stroke from ALS using facial motion in the Toronto NeuroFace dataset, with Dr. Mohammad Faisal.
- **Nov 2026:** ICECE 2026 paper accepted for oral presentation.
- **Oct 2026:** "Age-Robust Stroke Detection and Paretic-Side Identification Using Nasolabial Fold Asymmetry and Clinical Data" submitted to *IEEE Journal of Biomedical and Health Informatics*; under review.
- **Sep 2026:** "A Low-Cost Integrated Motorcycle Theft Detection and Monitoring System Using Arduino, ESP32-CAM, and GSM/GPS Technologies" accepted in the *Journal of the EEE Division, IEB*.
- **Sep 2026:** "Rare-Attack Blindness in Federated Intrusion Detection for the Internet of Medical Things" submitted to ICECE 2026; under review.
- **Aug 2026:** BUET Ethical Review Committee approval and RISE Basic Research Grant for a multimodal stroke study.
- **Jul 2026:** Abstract accepted at the AABEA 2026 Biennial Convention for "When Scale Flips the Answer: Corridor-Level Deep Reinforcement Learning for Traffic Signal Control on a Simulated Dhaka Arterial"; full paper under review.
- **Jun 2026:** Completed B.Sc. in EEE at BUET.

## Selected Publications

1. **R. Nusrat**, M. R. Rahman, I. J. Riya, and M. Faisal, "Age-Robust Stroke Detection and Paretic-Side Identification Using Nasolabial Fold Asymmetry and Clinical Data," *IEEE Journal of Biomedical and Health Informatics*, under review, 2026.
2. **R. Nusrat** and M. A. Haque, "Device, Protocol and Demographic Confounding in Smartwatch-Based Parkinson's Disease Classification: A Confound-Controlled Re-Analysis of the PADS Dataset," *Computers in Biology and Medicine*, under review, 2026. [[Code]](https://github.com/raisa-nusrat/pads-confounding)
3. **R. Nusrat**, "Rare-Attack Blindness in Federated Intrusion Detection for the Internet of Medical Things," *ICECE 2026*, presented (oral), to appear in *IEEE Xplore*.
4. **R. Nusrat**, "When Scale Flips the Answer: Corridor-Level Deep Reinforcement Learning for Traffic Signal Control on a Simulated Dhaka Arterial," *AABEA 2026 Biennial Convention*, abstract accepted.
5. **R. Nusrat**, M. S. Raihan, S. M. R. Rahman, H. Saha, and S. S. Ahbab, "A Low-Cost Integrated Motorcycle Theft Detection and Monitoring System Using Arduino, ESP32-CAM, and GSM/GPS Technologies," *Journal of the EEE Division, IEB*, accepted, 2026.

The full list, thesis details, and manuscripts in preparation are on the [Research](/research/) page.

## Research Interests

- Deep Learning for Medical Imaging
- Facial Analysis for Neurological Disorder Detection (stroke, ALS, Parkinson's disease)
- Multimodal Clinical AI (imaging + clinical data fusion)
- Explainable and Generalizable Healthcare AI
- Bio-Inspired Robotics and Autonomous Systems

## Selected Projects

**Stroke Detection from Facial Asymmetry and Clinical Data** (Undergraduate Thesis)  
*PyTorch, EfficientNet-B0, explainable AI*  
Siamese network comparing left and right facial regions around the nasolabial folds, fused with a model on 38 routine laboratory features, and tested on held-out external patients.

**Stroke vs. ALS from Facial Motion** (in progress, with Dr. Mohammad Faisal)  
*Toronto NeuroFace dataset, video analysis*  
Measuring left-right asymmetry of facial movement during oro-facial gestures to tell post-stroke patients apart from people with ALS.

**Confounding in Smartwatch-Based Parkinson's Detection** (with Dr. Mohammad Ariful Haque)  
*Python, scikit-learn, signal processing*  
Re-analysis of the PADS dataset (469 people, two wrists, 11 tasks). The movement signal predicted the watch model with AUC 0.93. Under full sex, age and device control, Parkinson's vs. other disorders fell from AUC 0.75 to 0.70, while Parkinson's vs. healthy controls held at 0.89.

**HIVE-R: Bio-Inspired Rescue Drone for GPS-Denied Environments**  
*Pixhawk, Raspberry Pi, YOLOv8*  
Swarm-inspired drone using camera-IMU visual odometry for navigation and YOLOv8-Nano human detection with fuzzy augmentation for low-visibility conditions.

**Motorcycle Theft Detection and Monitoring System**  
*Arduino, ESP32-CAM, GSM/GPS*  
PIN-locked ignition, live camera view, and GPS/SMS tracking in a working prototype costing about 3800 BDT.

Details, figures, and more projects are on the [Projects](/portfolio/) page.

## Teaching Experience

**Mathematics Tutor (International)** — 2025 – Present  
Teaching students in Australia on the Edexcel curriculum.

**Private Tutor (International)** — 2024 – 2025  
One-on-one online tutoring for a Stony Brook University (USA) undergraduate in circuit analysis, signals and systems, and advanced calculus.

**Content Developer and Academic Support, Udvash Academic & Admission Care** — 2022 – 2023  
Wrote conceptual questions and provided real-time online Q&A support.

**Private Tutor (National Curriculum)** — 2022 – Present  
Physics and Mathematics for Classes 9–12 (SSC/HSC).

## Industrial Training

**Industrial Attachment, Bangladesh Television (BTV)**  
Satellite communication, high-power RF transmission, and studio broadcasting electronics.

## Awards

- Champion, Integration Bee, organized by Tachyon

## Technical Skills

**Programming:** Python, MATLAB, C/C++, LaTeX  
**Machine Learning:** PyTorch, scikit-learn, OpenCV, YOLOv8  
**Design and Simulation:** MATLAB/Simulink, SUMO, PSpice, Proteus, Verilog, Quartus, AutoCAD  
**Hardware:** Arduino, ESP32-CAM, Raspberry Pi, Pixhawk, IMU, GPS/GSM modules

## Education

**B.Sc. in Electrical and Electronic Engineering**  
Bangladesh University of Engineering and Technology (BUET), 2020 – June 2026  
Thesis: *A Multimodal Deep Learning Framework for Stroke Detection from Facial Asymmetry and Clinical Data with Explainable AI and External Validation*  
Supervisor: Dr. Mohammad Faisal, Professor, Department of EEE, BUET

## Contact

**Email:** [raisanusrat0@gmail.com](mailto:raisanusrat0@gmail.com)  
**Institutional email:** [2006132@eee.buet.ac.bd](mailto:2006132@eee.buet.ac.bd)
