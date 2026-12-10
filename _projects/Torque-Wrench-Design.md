---
layout: project
title: Torque Wrench Design & Analysis
description: Design and finite-element analysis of a titanium 3/8-inch-drive torque wrench rated for 600 in-lbf.
technologies: [Autodesk Fusion, ANSYS Static Structural, MATLAB, Granta EduPack, Beam Theory, Finite Element Analysis]
image: /assets/images/torque-wrench-cad.png
imagealt: CAD model of the torque wrench and its 16-inch moment arm
status: Completed
---

<p class="project-status">MAE 3270 · Mechanical Engineering Design · Cornell University</p>

**Team:** Hayden Bergschneider and Joaquin Perez

## Project Overview

This project developed a non-ratcheting, 3/8-inch-drive torque wrench for a target torque of **600 in-lbf**. The design combines beam-theory sizing and MATLAB calculations with material screening, CAD modeling in Autodesk Fusion, and static structural analysis in ANSYS. A 16-inch moment arm converts the target torque to a 37.5-lbf end load.

The design objective balanced useful handle deflection with strength, fracture, and fatigue safety requirements. The team selected Ti-13V-11Cr-3Al, then compared uniform-beam calculations with finite-element results for the refined wrench geometry.

## Design and Material Selection

The final CAD design uses a narrowed handle and wider drive head, with a tapered transition intended to reduce abrupt changes in section. The selected titanium alloy had the highest allowable-stress-to-modulus ratio among the three materials screened, supporting the design's deflection goal.

<div class="table-responsive">
  <table class="table table-striped table-bordered align-middle">
    <caption class="caption-top"><strong>Final design dimensions</strong></caption>
    <tbody>
      <tr><th scope="row">Overall length</th><td>18.00 in</td><th scope="row">Moment arm</th><td>16.00 in</td></tr>
      <tr><th scope="row">Handle width</th><td>0.35 in</td><th scope="row">Handle thickness</th><td>0.60 in</td></tr>
      <tr><th scope="row">Head width</th><td>1.00 in</td><th scope="row">Square drive</th><td>0.375 × 0.375 in</td></tr>
      <tr><th scope="row">Drive height</th><td>0.50 in</td><th scope="row">Clamped drive height</th><td>0.40 in</td></tr>
    </tbody>
  </table>
</div>

<figure class="project-figure">
  <img src="{{ '/assets/images/torque-wrench-cad.png' | relative_url }}" alt="Autodesk Fusion CAD model of the torque wrench showing the long handle and 16-inch moment arm" loading="lazy">
  <figcaption>CAD model of the designed wrench. The report specifies an 18-inch overall length and a 16-inch moment arm.</figcaption>
</figure>

<figure class="project-figure">
  <img src="{{ '/assets/images/torque-wrench-material-screening.png' | relative_url }}" alt="Granta material-screening chart comparing yield strength divided by Young's modulus with material price" loading="lazy">
  <figcaption>Material-screening chart used to compare elastic strength potential with price; Ti-13V-11Cr-3Al was selected after considering the yield, fracture, and fatigue limits.</figcaption>
</figure>

## Analysis Results

The ANSYS model constrained the upper 0.40 in of the square drive and applied a 37.5-lbf lateral force at the end of the handle, representing 600 in-lbf about the drive center.

<div class="table-responsive">
  <table class="table table-striped table-bordered align-middle">
    <caption class="caption-top"><strong>Uniform-beam calculations and reported ANSYS results</strong></caption>
    <thead class="table-light">
      <tr><th scope="col">Metric</th><th scope="col">Beam calculation</th><th scope="col">ANSYS</th><th scope="col">Requirement</th></tr>
    </thead>
    <tbody>
      <tr><th scope="row">Maximum normal stress</th><td>48.98 ksi</td><td>53.38 ksi</td><td>—</td></tr>
      <tr><th scope="row">Load-end deflection</th><td>1.465 in</td><td>1.169 in</td><td>≥ 1.00 in</td></tr>
      <tr><th scope="row">Strength safety factor</th><td>3.27</td><td>2.45</td><td>≥ 2.00</td></tr>
      <tr><th scope="row">Fracture safety factor</th><td>3.51</td><td>3.15</td><td>≥ 2.00</td></tr>
      <tr><th scope="row">Fatigue safety factor</th><td>1.58</td><td>1.45</td><td>≥ 1.50</td></tr>
    </tbody>
  </table>
</div>

The reported ANSYS deflection, strength, and fracture results meet their listed thresholds. **The reported ANSYS fatigue safety factor is 1.45, below the 1.50 requirement.** The report suggests mesh sensitivity as the reason and describes the result as a pass; since the displayed value is below the criterion, fatigue should be treated as unresolved pending verification.

<figure class="project-figure">
  <img src="{{ '/assets/images/torque-wrench-stress.png' | relative_url }}" alt="ANSYS longitudinal normal-stress contour on the torque wrench, with a reported maximum of 53.382 ksi" loading="lazy">
  <figcaption>ANSYS longitudinal normal-stress contour for the improved design; the report lists a maximum of 53.382 ksi and a minimum of −53.397 ksi.</figcaption>
</figure>

<figure class="project-figure">
  <img src="{{ '/assets/images/torque-wrench-principal-stress.png' | relative_url }}" alt="ANSYS maximum principal stress contour on the torque wrench, with a reported peak tensile stress of 54.655 ksi" loading="lazy">
  <figcaption>ANSYS maximum-principal-stress contour; the report lists a peak tensile stress of 54.655 ksi.</figcaption>
</figure>

## Weight and Manufacturing

The final CAD volume is **5.0783 in³**. Using the selected alloy density of 0.174 lb/in³, the report estimates a finished weight of **0.884 lb** and a raw-material cost of **$11.93** at $13.50/lb. This is a material estimate, not a retail price or a complete manufacturing cost; machining time and material waste are not included.

These are design calculations and static finite-element results; the report does not document physical wrench testing.

## Project Report

The original report contains the baseline comparison, material-screening tables, additional ANSYS figures, reflections, and MATLAB calculations.

<p class="report-actions">
  <a class="btn btn-primary" href="{{ '/assets/reports/Torque-Wrench-Design-Report.docx' | relative_url }}" download>Download Full Project Report (DOCX)</a>
</p>
