---
layout: project
title: Analysis of Thruster Configurations for Holonomic Control of an Autonomous Surface Vessel
description: "Comparing four thruster layouts to see how they affect a surface vessel’s ability to move forward, move sideways, and turn."
technologies: "State-space modeling, PID control, thrust allocation, simulation"
# image: /assets/images/surface_vessel.jpg
---

For our MAE 3260 final group work, I worked with James Xiao, Johanna Stuard, and Hillary Browne to study how the placement and angle of four thrusters affect the motion of a small autonomous surface vessel. My role was to derive how each thruster contributes to the boat’s forward force, sideways force, and turning moment. We compared four layouts in simulation using the same PID controller settings. The X-shaped layout could produce more forward or sideways thrust than the other layouts that could move sideways, while the plus layout tracked the combined forward and sideways command more closely in our diagonal-motion test.

## Proposal and Report

- [View the proposal]({{ '/assets/documents/surface_vessel_proposal.pdf' | relative_url }})
- [View the final report]({{ '/assets/documents/surface_vessel_report.pdf' | relative_url }})
