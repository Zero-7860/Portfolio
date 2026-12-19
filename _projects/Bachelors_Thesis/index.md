---
layout: post
title: SAM Control-Surface Optimization & 6-DOF Flight Dynamics
description: Particle Swarm Optimization (PSO), coupled FSI verification, and 6-DOF MATLAB/Simulink modeling during my engineering internship at CEMILAC, DRDO (published at SAROD 2024).
skills:
  - ANSYS Fluent
  - Fluid-Structure Interaction (FSI)
  - MATLAB / Simulink
  - Particle Swarm Optimization (PSO)
  - 6-DOF Flight Mechanics
main-image: /cover-pso-workflow.png
---

## Overview
During my engineering internship at the **Centre for Military Airworthiness & Certification (CEMILAC), DRDO** (Jan 2024 – May 2024), I worked on aerodynamic optimization, structural load verification, and closed-loop flight dynamics modeling for surface-to-air missile (SAM) control surfaces. Elements of this research were published in the **SAROD 2024** conference proceedings (*Enhancing Performance of SAM Interceptors through Control Surface Optimisation Using PSO*).

{% include image-gallery.html images="drag-clcd-comparison.png, fsi-load-cases.png" height="380" %}

## Engineering Approach
* **Aerodynamic Optimization:** Trained a Particle Swarm Optimization (PSO) model on empirical aerodynamic data to optimize control-surface geometry, then benchmarked candidate configurations in **ANSYS Fluent**.
* **Coupled FSI Load Verification:** Evaluated interceptor structural resilience across **three dynamic flight load cases** using coupled transient ANSYS Fluent and structural analyses to verify safety compliance under extreme operating loads.
* **6-DOF Flight Simulation:** Built a high-fidelity 6-DOF flight dynamics model in **MATLAB/Simulink** driven by the evaluated aerodynamic coefficients to assess closed-loop control stability.

## Key Outcomes
* Reduced control-surface aerodynamic drag by **3%** and outperformed preceding design iterations by **9.5% in lift-to-drag efficiency**, meeting military airworthiness certification criteria.
* Achieved rapid closed-loop control stabilization in simulation with a system response latency **under 0.20 seconds**.

{% include image-gallery.html images="simulink-6dof-response.png" height="380" %}

