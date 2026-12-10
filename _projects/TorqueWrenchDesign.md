---
layout: project
title: Torque Wrench Design
description: "Redesigning a 3/8-inch beam torque wrench to improve deflection while meeting strength, fracture, and fatigue requirements."
technologies: "MATLAB, Granta EduPack, CAD, ANSYS"
image: /assets/images/TorqueWrench.png
---

For this MAE 3270 project, I worked with Mehrab Hossain to redesign a non-ratcheting, 3/8-inch-drive beam torque wrench rated for 600 in·lbf. The goal was to make the handle deflect at least 1 inch at the rated torque so the wrench would be easier to read, while meeting the safety requirements for yielding, crack growth, and fatigue.

I started by analyzing the provided M42 steel baseline. My hand calculations showed that it fell short in two areas: the handle deflected only 0.421 inches, and its safety factor against crack growth was 1.06, below the required 2.0. This gave me a starting point for the redesign. Lengthening the handle increased its deflection without changing the nominal bending stress at the same torque. Widening the handle reduced that stress, but it also made the handle stiffer and reduced the deflection we needed.

I used MATLAB to iterate the handle dimensions and Granta EduPack to screen materials for stiffness, yield strength, fracture toughness, and fatigue strength. I selected quenched-and-tempered AISI 4340 steel and settled on a handle 0.40 inches wide and 0.50 inches thick, with the load applied 22 inches from the drive axis. The hand calculations predicted 1.190 inches of deflection and safety factors of 4.82 for yielding, 4.02 for crack growth, and 2.31 for fatigue, meeting all four requirements in the beam model.

I then built the revised wrench in Fusion 360 and handed the CAD model to Mehrab, who ran the finite element analysis in ANSYS. That gave us a way to compare the beam calculations with the stress and deformation of the full geometry, including the area where the square drive joins the handle.

## Project Report

[View the final report (PDF)]({{ '/assets/torque_wrench_report.pdf' | relative_url }})

