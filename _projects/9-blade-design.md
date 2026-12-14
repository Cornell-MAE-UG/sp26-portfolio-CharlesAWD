---
layout: project
title: Windmill Blade Design
description: Blade Design
technologies: [CAD, LabView, Python]
image: /assets/images/blade.jpg
---




## Project overview

Our team designed and tested a blade for a three-blade model wind turbine in the Big Blue wind tunnel. The goal was to develop a blade that could produce high shaft power at a design wind speed of 5 m/s while meeting the project's size and material constraints. We selected the SG6043 airfoil and designed a 6-inch blade with a 1-inch hub attachment.

## Design process

We used a Python blade-element model with 20 radial stations to set the blade geometry for a target tip-speed ratio of 6 (the blade-tip speed divided by the incoming wind speed). The resulting design used a chord that tapered from 40 mm at the root to 28 mm at the tip, with pitch twisting from 26.4° at the root to -3.7° at the tip. The team then modeled the blade in Fusion and printed it in Accura 25 resin. The final geometry met the 6.00-inch blade-radius limit and the 2.00-inch axial-distance limit.

## Testing and results

We tested the three-blade rotor in the Big Blue wind tunnel at fixed fan settings of 7, 8, and 9 Hz. During each run, we increased the torque-brake load and recorded wind speed, rotation rate, brake torque, and shaft power. The 8 Hz run captured a peak of 0.753 W at 1,158 RPM, at a tip-speed ratio of about 5.8, close to the design target of 6. At the same fan setting, this was 15% higher than the best power recorded in Lab 4. The 7 and 9 Hz runs ended when the rotor stopped before their power peaks, and the Pitot reading drift and unmeasured rig friction limited the accuracy of the performance estimates.

<img src="{{ '/assets/images/blade_results.jpg' | relative_url }}" alt="Windmill results" style="width: 100%; height: auto;">

## Contribution

My main role was the mathematical analysis alongside Bryan. I contributed to the calculations used to develop the blade geometry and to the analysis of the measured performance. I also helped write the final report and prepare the project presentation.

[Final Report]({{ "/projects/assets/SG6043FinalReport.pdf" | relative_url }})


