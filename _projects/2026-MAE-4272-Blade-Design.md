---
title: "Wind Turbine Blade Design and Experimental Validation"
layout: single
---

**Cornell University | MAE 4272 | Fall 2026**

## Project Overview

As part of Cornell University's MAE 4272 course, my team was tasked with designing, manufacturing, and experimentally validating a small-scale horizontal-axis wind turbine. The primary objective was to maximize mechanical power output at a wind speed of 5 m/s while maintaining at least 60% of this power at neighboring wind speeds. The design was subject to several geometric, structural, manufacturing, and operational constraints, including a maximum blade length of 6 inches and a maximum rotational speed of 2,000 RPM. The project provided an opportunity to apply aerodynamic theory to a physical engineering problem while balancing performance, structural integrity, and manufacturability.

## Design Process

Our team developed a three-bladed rotor utilizing a NACA 4412 airfoil, selected for its cambered geometry and favorable lift-generating characteristics at relatively low angles of attack. A blade length of 5.802 inches was selected to maximize the rotor swept area while remaining within the geometric constraints. The blade incorporated a tapered chord distribution to account for increasing relative airflow velocity toward the blade tip and reduce unnecessary aerodynamic drag. Additionally, approximately 46 degrees of spanwise twist was incorporated to maintain favorable local angles of attack across the blade. Analytical structural calculations were performed to evaluate bending stresses and verify the structural feasibility of the design. The final geometry was developed in CAD, manufactured through 3D printing using Accura 25 resin, and integrated into the existing experimental turbine assembly.

## Experimental Testing and Results

The manufactured rotor was evaluated through controlled wind tunnel testing at four wind speeds ranging from 2.64 to 5.16 m/s. A magnetic particle brake was used to vary the applied torque, while LabVIEW was used to record wind speed, rotational speed, torque, and mechanical power output. The experimental data was processed to generate power curves and evaluate the relationship between power coefficient and tip-speed ratio. The highest measured mechanical power output was 1.178 W at 902 RPM and a wind speed of 5.16 m/s, corresponding to a power coefficient of 14.92%. At 4.50 m/s, the rotor matched the maximum measured power output of the highest-performing previously tested rotor while operating at approximately 14% lower rotational speed. Although the design satisfied its geometric and operational constraints, it achieved 55.5% power retention against the 60% target. Future iterations would incorporate CFD-driven optimization of the chord and twist distributions to improve performance across a broader range of wind speeds.

## My Contribution

My contributions focused on the engineering design process, aerodynamic design justification, and evaluation of the final blade geometry. I contributed to the selection and justification of key design parameters, including airfoil geometry, blade length, chord distribution, and spanwise pitch. I also contributed to the technical documentation of the project, connecting our design decisions to fundamental aerodynamic principles and engineering constraints. Through this project, I gained practical experience in aerodynamic design, engineering trade-offs, design for additive manufacturing, and experimental validation. The experience reinforced the importance of integrating analytical modeling with physical testing and using experimental results to identify opportunities for future design improvements.

![Blade CAD Model]({{ site.baseurl }}/assets/images/blade.png)

*Figure 1: Final wind turbine blade geometry.*

![Maximum Mechanical Power]({{ site.baseurl }}/assets/images/maxpower.png)

*Figure 2: Maximum measured mechanical power at each wind speed.*

![Experimental Power Curves]({{ site.baseurl }}/assets/images/powercurves.png)

*Figure 3: Mechanical power versus rotational speed at different wind speeds.*
