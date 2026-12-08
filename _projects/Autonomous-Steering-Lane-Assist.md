---
layout: project
title: Autonomous Steering & Lane Assist
description: Simulation and controller design for an automotive lane-keeping assistance system.
technologies: [MATLAB, Simulink, Feedback Control, PD Controller Design, System Stability, Dynamic System Modeling, Disturbance Response Analysis]
image: /assets/images/autonomous-steering-figure-6.png
imagealt: Simulink model of the closed-loop lane-keeping assistance system
status: Completed
---

<p class="project-status">Completed · December 2026</p>

**Course:** MAE 3260 – System Dynamics, Cornell University  
**Team:** Hayden Bergschneider and Joaquin Perez

## Project Overview

For our final System Dynamics project, my teammate and I modeled and simulated an automotive lane-keeping assistance system designed to correct a vehicle's lateral position when subjected to road disturbances. We compared three configurations: an open-loop system, a continuously active proportional-derivative (PD) controller, and a threshold-activated PD controller. Our goal was to prevent the vehicle from leaving its lane while minimizing unnecessary steering corrections and maintaining passenger comfort. All results on this page are from simulations, not physical vehicle testing.

## My Contributions

My primary responsibilities were developing the closed-loop system, designing controller activation and deactivation parameters, and implementing the system in MATLAB and Simulink with AI-assisted development. I evaluated proportional and derivative controller gains, analyzed closed-loop poles and system stability, and compared the three control configurations under simulated road disturbances.

Joaquin Perez was primarily responsible for deriving the governing differential equations, linearizing the vehicle model, and developing the open-loop system. I built on his mathematical model to implement and analyze the feedback-controlled system.

## Controller Design

The final controller and activation logic used these parameters:

- **Proportional gain:** Kp = 0.012
- **Derivative gain:** Kd = 0.020
- **Vehicle speed:** 25 m/s
- **Controller activation:** Less than 0.5 m of lane-edge clearance
- **Controller deactivation:** Within 0.025 m of the lane center, with lateral velocity below 0.015 m/s for at least 0.5 seconds

## Simulation Results

The comparison below summarizes the three simulated configurations. The open-loop and controller results are model outputs and do not represent physical vehicle tests.

<div class="table-responsive">
  <table class="table table-striped table-bordered align-middle">
    <caption class="caption-top"><strong>Figure 9.</strong> Final simulation data from the project report.</caption>
    <thead class="table-light">
      <tr>
        <th scope="col">Performance Metric</th>
        <th scope="col">Open Loop</th>
        <th scope="col">Continuous PD</th>
        <th scope="col">Threshold-Activated PD</th>
      </tr>
    </thead>
    <tbody>
      <tr><th scope="row">Maximum lateral displacement</th><td>1.3 m</td><td>0.6 m</td><td>0.6 m</td></tr>
      <tr><th scope="row">Final lateral displacement</th><td>0.7 m</td><td>0.0009 m</td><td>0.0049 m</td></tr>
      <tr><th scope="row">Maximum steering angle</th><td>0°</td><td>0.297°</td><td>0.482°</td></tr>
      <tr><th scope="row">Controller active time</th><td>0 s</td><td>20 s</td><td>14 s</td></tr>
      <tr><th scope="row">Vehicle leaves lane</th><td>Yes</td><td>No</td><td>No</td></tr>
    </tbody>
  </table>
</div>

Key findings from the simulations:

- The feedback configurations reduced maximum lateral displacement by approximately **54%** compared with open loop.
- The threshold-activated controller reduced active time by **30%** compared with the continuously active controller.
- Both feedback-controlled configurations prevented the vehicle from leaving its lane in the simulation.
- All closed-loop poles had negative real components, indicating stability for the linear closed-loop model.

## Project Figures

<figure class="project-figure">
  <img src="{{ '/assets/images/autonomous-steering-figure-1.png' | relative_url }}" alt="Top-down vehicle and lane geometry used in the model" loading="lazy">
  <figcaption><strong>Figure 1.</strong> Vehicle and lane geometry, including lateral offset, heading, steering angle, road drift, and lane-edge clearance.</figcaption>
</figure>

<figure class="project-figure">
  <img src="{{ '/assets/images/autonomous-steering-figure-5.jpg' | relative_url }}" alt="Closed-loop lane-keeping control block diagram" loading="lazy">
  <figcaption><strong>Figure 5.</strong> Closed-loop block diagram for the lane-keeping system.</figcaption>
</figure>

<figure class="project-figure">
  <img src="{{ '/assets/images/autonomous-steering-figure-6.png' | relative_url }}" alt="MATLAB Simulink model of the closed-loop lane-keeping system" loading="lazy">
  <figcaption><strong>Figure 6.</strong> Simulink model of the closed-loop lane-keeping system.</figcaption>
</figure>

<figure class="project-figure">
  <img src="{{ '/assets/images/autonomous-steering-figure-8.png' | relative_url }}" alt="Comparison of system responses for different proportional and derivative controller gains" loading="lazy">
  <figcaption><strong>Figure 8.</strong> Comparison of simulated responses for different PD controller gains.</figcaption>
</figure>

## What I Learned

This project strengthened my understanding of feedback control systems and how mathematical models can be used to solve real-world engineering problems. I gained practical experience implementing dynamic systems in MATLAB and Simulink, selecting controller gains, evaluating system stability, and balancing competing design objectives such as responsiveness, steering effort, and passenger comfort.

## Technical Skills

- MATLAB
- Simulink
- Feedback control systems
- PD controller design
- Transfer functions
- System stability and pole analysis
- Dynamic system modeling
- Disturbance response analysis
- Engineering simulation

## Final Project Report

The complete report, including its original figures and references, is available below.

<p class="report-actions">
  <a class="btn btn-primary" href="#full-project-report">View Full Project Report</a>
  <a class="btn btn-outline-primary" href="{{ '/assets/reports/Autonomous-Steering-Lane-Assist-Project-Report.docx' | relative_url }}" download>Download Project Report (DOCX)</a>
  <a class="btn btn-outline-primary" href="{{ '/assets/reports/Autonomous-Steering-Lane-Assist-Project-Report.pdf' | relative_url }}" download>Download Project Report (PDF)</a>
</p>

<div id="full-project-report" class="project-report">
  <iframe src="{{ '/assets/reports/Autonomous-Steering-Lane-Assist-Project-Report.pdf' | relative_url }}" title="Complete Autonomous Steering and Lane Assist project report" loading="lazy"></iframe>
</div>
