# Unified Dimensionless Cutting Framework (UDCF): A Reduced-Order Energy Criterion for Dynamic Material Separation and Real-Time control   (IPCR Digital Twin v3.5)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24947743.svg)](https://doi.org/10.5281/zenodo.24947743)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0000--9001--2643-brightgreen)](https://orcid.org/0009-0000-9001-2643)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/badge/Version-3.5_Digital_Twin-blue)](https://github.com/cliffordyeboah886-wq/yeboah-impact-pendulum-rig)

## 📌 Overview
This repository contains the finalized computational framework and simulation tools for **IPCR v3.5**, based on **UDCF**. This version introduces a refined geometric perspective on mechanical separation, moving beyond simple contact area to a dynamic **Shear-Plane Cross-Section** analysis.

## 🚀 Key Updates in v3.5
- **Geometric Refinement:** Replaced "Contact Area" with "Shear-Plane Cross-Section" ($A = L_e \times d$), where $L_e$ is the effective length and $d$ is the specimen thickness.
- **Critical Velocity ($v_c$):** Introduced the mathematical threshold required to achieve successful mechanical separation.
- **Dimensionless Separation Index ($\eta$):** Updated the governing equation to incorporate the recovery factor ($k_Y$) and the refined shear-plane area.

## 📖 Governing Mathematical Framework

### 1. Impact Velocity ($v$)
Calculates the velocity at the point of impact, accounting for gravitational potential and system friction losses:
$$v = \sqrt{\frac{2[mgL(1-\cos\theta) - 0.45]}{m}}$$

### 2. Dimensionless Separation Index ($\eta$)
Determines the efficiency of the separation. A value of $\eta \ge 1$ indicates a successful severing of the specimen:
$$\eta = k_Y \left( \frac{mv^2}{2 \cdot d \cdot \tau_{ult} \cdot A} \right)$$

### 3. Critical Velocity ($v_c$)
The minimum velocity required for the tool to overcome the material's shear resistance:
$$v_c = \sqrt{\frac{2 \cdot d \cdot \tau_{ult} \cdot A}{m \cdot k_Y}}$$

*Where A = L_e x d*

## 📖 Citation
If you use this framework or the theoretical principles of Yeboah's Law in your research, please cite it as follows:

> Yeboah, C. (2026). *UDCF IPCR Digital Twin: A Geometric Framework for Mechanical Separation and Impact Mechanics (v3.5)*. Software available at: https://github.com/cliffordyeboah886-wq/yeboah-impact-pendulum-rig

## 🛠️ Installation & Usage
To run the Digital Twin simulation locally:

1. **Clone this repository:** 
   ```bash
   git clone https://github.com/cliffordyeboah886-wq/yeboah-impact-pendulum-rig.git
