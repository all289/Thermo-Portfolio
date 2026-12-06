---
layout: project
title: Conversion of Automobile AC System from R-134a to R-1234yf
description: ENGRD 2210 Portfolio
technologies:
  - Thermodynamic tables
featured: false   # change to true to always show this project on your home page
image: /assets/images/cover_image.jpg
imagealt: Diagram of thermodynamic cycle device with an expansion valve, condenser, compressor, and evaporator
---

Part A: Determine the R-1234yf operating pressures

1: From the R-1234yf saturated-temperature table, determine the evaporator pressure at 5 ◦C.

At the evaporator temperature of 5C, P1 = P4 = Psat(5C) = 3.73 bar absolute.

2: Determine the condenser pressure at 50 ◦C.

At the condenser temperature of 50C, P2 = P3 = Psat(50C) = 13.02 bar abolute.

3: Calculate the compressor pressure ratio. Compare it with the R-134a pressure ratio.

Pressure ratio = P2/P1. (Pressure leaving compressor/pressure entering compressor)

Ratio(R-1234yf) = 13.02 bar / 3.73 bar = 3.49.

Ratio(R-134a) = 13.189 bar / 3.626 bar = 3.637.

The compressor pressure ratio for R-134a is higher than the ratio for R-1234yf.

/

Part B: Determine the four thermodynamic states

1: State 1: Determine h1, s1, and v1 for saturated R-1234yf vapor at 5 ◦C.

h1 = hg(5C) = 366.5200 kJ/kg, s1 = sg(5C) = 1.5987 kJ/kgK, v1 = vg(5C) = 0.0482 m3/kg.

2: State 3: Determine h3 for saturated R-1234yf liquid at 50 ◦C.

h3 = hf(50C) = 269.8500 kJ/kg.

3: State 4: Apply the isenthalpic expansion-valve relation, h4 = h3. Determine the
quality x4 at the evaporator pressure.

h4 = h3 = 269.8500 kJ/kg. P4 = 3.73 bar absolute.

Quality x4 = (h4-hf(3.73))/(hg(3.73)-hf(3.73)) = (269.8500 - 206.5100)/(366.5200 - 206.5100) = 0.396

4: State 2s: At the condenser pressure, use s2s = s1 to determine the isentropic compressor
discharge enthalpy h2s. You may need to interpolate in the R-1234yf superheated-vapor
table. Check whether this state is in the superheated region or inside the saturation
dome.

s2s = s1 = 1.5987 kJ/kg. P2 = 13.02 bar absolute. sf(13.02) < s2s < sg(13.02), so this state is inside the saturation dome.

Quality x2s = (s2s-sf(13.02))/(sg(13.02)-sf(13.02)) = (1.5987 - 1.2312)/(1.6092-1.2312) = 0.972

h2s = hf + x2s*(hg-hf) = 269.8500 + 0.972*(391.9800-269.8500) = 388.560 kJ/kg

5: State 2: Use the specified compressor isentropic efficiency of 0.75 to determine the
actual discharge enthalpy h2. Use ηc = (h2s − h1)/(h2 − h1) and solve for h2.

ηc = 0.75 = (h2s − h1)/(h2 − h1), so h2 = h1 + (h2s-h1)/ηc = 366.5200 + (388.560-366.5200)/0.75 = 395.907

h2 > hg(13.02), so state 2 is superheated.

Required complete R-1234yf state table showing pressure, temperature or phase description,
enthalpy, and any required entropy or specific-volume values:

![R-1234yf state table]({{ "/assets/images/Screenshot 2026-12-05 124503.png" | relative_url }}){: .inline-image-l}



/

Part C: Calculate R-1234yf system performance. Calculate the following quantities:

1: Refrigeration effect, qe = h1 − h4.

qe = h1 - h4 = 366.5200 - 269.8500 = 96.67 kJ/kg

2: Required refrigerant mass flow rate, using ˙Qe = 6.50 kW.

˙m1234yf = ˙Qe/qe = 6.50 kW / 96.67 kJ/kg = 0.06724 kg/s

3: Compressor power, ˙Wc = ˙m(h2 − h1).

˙Wc = ˙m(h2 − h1) = 0.06724 kg/s*(395.9070 kJ/kg - 366.5200 kJ/kg) = 1.980 kW

4: Cooling COP, COPR = ˙Qe/˙Wc.

COPR = ˙Qe/˙Wc = 6.50 kW / 1.980 kW = 3.283

5: Condenser heat-rejection rate, ˙Qc = ˙Qe + ˙Wc.

˙Qc = ˙Qe + ˙Wc = 6.50 kW + 1.980 kW = 8.48 kW

6: Compressor inlet volumetric flow rate, ˙V1 = ˙mv1.

˙V1 = ˙mv1 = 0.06724 kg/s * 0.0482 m3/kg = 0.00324 m3/s or 11.667 m3/h

Required comparison table containing all R-134a and R-1234yf performance quantities:

![Performance comparison table]({{ "/assets/images/Screenshot 2026-12-05 130336.png" | relative_url }}){: .inline-image-l}

/

Part D: Evaluate the conversion. Compare your R-1234yf results with the R-134a baseline. Address each of the following:

1: How much does the required refrigerant mass flow rate change (in percent)?

Percent change: (R-1234yf value - R-134a value)/R-134a value * 100

(0.06724 kg/s - 0.05031 kg/s) / 0.05031 kg/s * 100 = +33.65%

The required refrigerant mass flow rate increases by 33.65%.

2: How much does the compressor inlet volumetric flow rate change (in percent)?

(11.667 m3/h - 10.19 m3/h) / 10.19 m3/h * 100 = +14.49%

The compressor inlet volumetric flow rate increases by 14.49%.

3: If compressor speed and volumetric efficiency remain unchanged, what change in
compressor displacement would be required to maintain the same cooling capacity?

(Vd,yf/Vd,134a) = (˙V1,yf/˙V1,134a) = 11.667 m3/h / 10.19 m3/h = 1.145

To get the cooling capacity of R-134a, the compressor displacement would have to be increased by 1.145 times the original displacement.

4: How does compressor power change?

Percent change: (R-1234yf value - R-134a value)/R-134a value * 100

(1.98 kW - 1.79 kW) / 1.79 kW * 100 = +10.61%

Compressor power increases by 10.61%, by 0.19 kW.

5: How does the cooling COP change?

(3.283 - 3.63) / 3.63 * 100 = -9.56%

The cooling COPR decreases by 9.56%, by -0.347 kW.

6: How does the condenser heat-rejection requirement change?

(8.48 kW - 8.29 kW) / 8.28 kW * 100 = 2.29%.

The condenser heat-rejection requirement increases by 2.29%, by 0.19 kW.

7: Which operating pressures change, and by how much?

Both the low (states 1 and 4) and high (states 2 and 3) operating pressures change.

Low: (3.73 bar - 3.626 bar) / 3.626 bar * 100 = +2.87%, 0.104 bar

High: (13.02 bar - 13.189 bar) / 13.189 bar * 100 = -1.28%, -0.169 bar

The state 1 and 4 pressure increases by 2.87%, at +0.104 bar, and the state 2 and 3 pressure decreases by 1.28%, at -0.169 bar.

8: Based on your calculations, explain why changing refrigerant may require changes to
the compressor and expansion valve even when the cooling capacity and evaporator
temperature are unchanged.

As shown in the compressor expansion calculation, changing refrigerant may require a different compressor displacement to keep the same cooling capacity. The expansion valve may need to change since the required mass flow rate is different, which is determined by design features of the expansion valve.git
