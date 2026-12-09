{\rtf1\ansi\ansicpg1252\cocoartf2822
\cocoatextscaling0\cocoaplatform0{\fonttbl\f0\fswiss\fcharset0 Helvetica;}
{\colortbl;\red255\green255\blue255;}
{\*\expandedcolortbl;;}
\margl1440\margr1440\vieww29200\viewh16100\viewkind0
\pard\tx720\tx1440\tx2160\tx2880\tx3600\tx4320\tx5040\tx5760\tx6480\tx7200\tx7920\tx8640\pardirnatural\partightenfactor0

\f0\fs24 \cf0 ---\
layout: project\
title: ENGRD 2020 Portfolio Project\
description: Truss Design\
featured: true\
image: /assets/images/dimensions.png\
imagealt: 6 panel Pratt truss bridge L = 12m\
---\
\
## 1. Summary and Design Goals\
Truss design for a 12 m bridge over a gorge in Ithaca using 30 kN total load.\
\
Symmetric 6 panel Pratt truss using aluminum segments.\
\
## 2. Idea Sketches\
\
![Initial sketches](/assets/images/sketch.png)\
\
- 6 panel Warren truss vs 6 panel Pratt truss\
- The 6 panel Pratt truss has steeper angles to it, which means it will create tension under downward load, avoiding buckling\
- Aluminum material\
- Pin (A), Roller (G)\
\
## 3. Picked Design\
\
![Dimensioned truss drawing](/assets/images/dimensions.png)\
\
- L - 12 m (each 2m), h = 2.4m, w = 2m\
- Diagonal L - sqrt(2.0^2 + 2.4^2) = 3.12m\
- Segment - 60 x 60 x 4 mm Al\
\
## 4. FBD\
\
![Free-body diagrams](/assets/images/fbd.png)\
\
- 30 kN total load - 15 kN per truss, split 3.0 kN at each bottom joint (H-L)\
- Added 0.2 kN for each due to self-weight. 3.0 kN + 0.2 kN = 3.2 kN\
- Reaction: R_Ay = R_Gy = (5 * 3.2) / 2 = 8.0 kN up. R_Ax = 0\
\
## 5. Compression Tension in each member\
+ tension T, - compression C\
\
- AB, GF (3.124m): -10.41 kN (C)\
- AH, GL (2m): +6.67kN (T)\
- HI, LK (2m): +6.67kN (T)\
- IJ, JK (2m): +10.67kN (T)\
- BC, FE (2m): -10.67kN (C)\
- CD, DE (2m): -12kN (C)\
- HB, LF (2.4m): +3.2kN (T)\
- IC, KE (2.4m): -4.8kN (C)\
- JD (2.4m): 0\
- BI, FK (3.124m): +6.25kN (T)\
- CJ, EJ (3.124m): +2.08kN (T)\
\
## 6. Material and Stress\
- Aluminum\
- E = 70GPa\
- theta y = 95MPa\
- p = 2700kg/m^3\
- 60 x 60 x 4 mm segment\
- Max axial stress: 12,000 / (8.96 x 10^-4) = 13.39 MPa\
- FS_yield = 95 / 13.39 = 7.09 > 2.0\
- Buckling AB: P_cr = pi^2 * (70 x 10^9) * (4.707 x 10^-7) / 3.124^2 = 33.32 kN\
- 33.32 / 10.41 = 3.2 > 2.0\
\
## 7. Deflection\
Virtual work with 1 kN down at J (f values from virtual load, L in m, F in kN):\
\
- AB, GF: F = -10.41, f = -0.6509, L = 3.124 -> F*f*L = 42.34\
- AH, HI, LK, GL: F = +6.67, f = +0.4167, L = 2.000 -> F*f*L = 22.24\
- IJ, JK: F = +10.67, f = +0.8333, L = 2.000 -> F*f*L = 35.57\
- BC, FE: F = -10.67, f = -0.8333, L = 2.000 -> F*f*L = 35.57\
- CD, DE: F = -12.00, f = -1.2500, L = 2.000 -> F*f*L = 60.00\
- BI, FK: F = +6.25, f = +0.6509, L = 3.124 -> F*f*L = 25.42\
- CJ, EJ: F = +2.08, f = +0.6509, L = 3.124 -> F*f*L = 8.46\
- IC, KE: F = -4.80, f = -0.5000, L = 2.400 -> F*f*L = 11.52\
- HB, JD, LF: f = 0.0000, L = 2.400 -> F*f*L = 0.00\
\
Sum of F*f*L = 241.12 kN*m.\
Deflection = 241,120 / ((70 x 10^9) * (8.96 x 10^-4)) = 0.00384 m = 3.84mm < 25mm.\
\
## 8. Total Mass\
- L truss = 12 + 8 + 5(2.4) + 6(3.124) = 50.7 m\
- Mass truss = 50.74 * (8.96 x 10^-4) * 2700 = 122.7 kg (1.23 kN)\
- Total mass = 2 * 122.7 = 245.5kg\
\
## 9. Comparison of Design\
- Design 1 (50x50x4): min FS_yield = 5.83, min FS_buckling = 1.78, deflection = 4.68 mm, mass (2 trusses) = 201.6 kg\
- < 2.0\
- Design 2 2 (60x60x4): min FS_yield = 7.09, min FS_buckling = 3.20, deflection = 3.84 mm, mass (2 trusses) = 245.5 kg\
- > 2.0 good\
\
## 10. Final Design Drawing\
\
![Final design drawing](/assets/images/final_design.png)\
\
- Addition: X shape connects the 2 trusses at the top}