---
layout: project
title: Air Conditioning Project
description: Redesign a automobile air-conditioner to use R-1234yf instead of R-134a
technologies:
  - Thermodynamics
featured: True   # change to true to always show this project on your home page
image: /assets/images/R-1234yf.jpg
imagealt: 
---

For this project I was asked to maintain the original cooling capacity of an existing air-conditioner design but replace the the R-134a with R-1234yf. 

Given assumptions:
![System Diagram]({{ site.baseurl }}/assets/images/system-diagram.jpg)

Work: 
![System Diagram]({{ site.baseurl }}/assets/images/thermo_a.jpg)
![System Diagram]({{ site.baseurl }}/assets/images/thermo_b.jpg)
![System Diagram]({{ site.baseurl }}/assets/images/thermo_c.jpg)
![System Diagram]({{ site.baseurl }}/assets/images/thermo_d.jpg)

Final performance comparison between R-134a and R-1234yf system:
![System Diagram]({{ site.baseurl }}/assets/images/thermo_e.jpg)

Final Analysis:
Because R-1234yf absorbs less heat per unit mass, the system requires a 33.65% greater mass flow rate and a 14.58% greater compressor inlet volumetric flow rate to maintain the same cooling capacity as R-134a. Assuming compressor speed and volumetric efficiency remain constant, the compressor displacement must also increase by 14.58%. Additionally, the evaporator pressure increases by 2.89%, while the condenser pressure decreases by 1.26%. To accommodate the changes in mass flow rate and operating pressures, the expansion valve may need to be recalibrated, and the compressor displacement must increase. Ultimately, while the conversion is possible, it decreases the cooling COP by 9.49% and increases the required compressor power by 10.52%. Therefore, R-134a is more energy efficient under these operating conditions.