# Evaluation-of-Radar-Range-Using-Scilab

Aim

To calculate the maximum range of a radar system using the Radar Range Equation and verify the results through Scilab programming.

Theory

The Radar Range Equation is a key relationship used in radar system design to determine the maximum distance (range) at which a radar can detect a target.

It is expressed as:
<img width="785" height="399" alt="image" src="https://github.com/user-attachments/assets/dd1ac585-d6ec-42d7-83d8-8deb63ff6237" />

Algorithm

1. Initialize constants:
>λ (wavelength) = 0.03 m
>σ (radar cross section) = 1 m²

2. Vary each parameter while keeping the others constant:
>Pt: 0.1 → 10
>Gt: 1 → 50
>Pm: 1e⁻¹⁵ → 1e⁻¹⁰

3. Compute maximum range using: R_max = ((Pt * Gt² * λ² * σ) / ((4π)³ * Pm))¼

4. Plot the following:
>Pt vs Rmax
>Gt vs Rmax
>Pm vs Rmax

Procedure

1. Refer to the Algorithm and write the Scilab code for the experiment.
2. Open Scilab on your system.
3. Create a New Editor File:
>Go to File → New → Script.
>Type Your Code in the editor window.
4. Save the File with a suitable name (e.g., radar_range.sce).
5. Execute the Code:
>Press F5 or click Execute → File with echo.
7. If Any Errors Occur:
>Review and correct the code.
>Save and run it again until it executes successfully.

code
```

Gr = 7;
w = 8;
sigma = 9;  
pmin = 1e-9;
Gt = 6;
Pt = 0.5:0.5:100;   
Rmax1 = (((Pt .* Gt .* Gr .* (w.^2) .* sigma) ./ (((4 * %pi).^3) .* pmin))).^(1/4);
subplot(3,1,1);
plot(Pt, Rmax1);

Pt = 20;
Gt = 0.1:0.1:9;     
Rmax2 = (((Pt .* Gt .* Gr .* (w.^2) .* sigma) ./ (((4 * %pi).^3) .* pmin))).^(1/4);
subplot(3,1,2);
plot(Gt, Rmax2);

Gt = 7;
pmin = 1e-14:1e-13:1e-9;  
Rmax3 = (((Pt .* Gt .* Gr .* (w.^2) .* sigma) ./ (((4 * %pi).^3) .* pmin))).^(1/4);
subplot(3,1,3);
plot(pmin, Rmax3);
```

output waveform

<img width="1733" height="979" alt="Screenshot 2026-03-27 120516" src="https://github.com/user-attachments/assets/df72f312-b6d5-435d-8626-6dc1335a4e68" />

Tabulation

<img width="1338" height="1933" alt="image" src="https://github.com/user-attachments/assets/e72d8f14-cd4d-4715-b1de-dfca2e8f40f7" />

Result

Thus, the maximum range of a radar system calculated using the Radar Range Equation is successfully verified using Scilab programming.# RADAR-RANGE-EQUATION
