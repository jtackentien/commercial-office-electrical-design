# Commercial Office Electrical Design (NEC 2023)

A complete electrical power and lighting design for a 1,585 sq ft single-story office suite, carried from the utility transformer to the last receptacle. Built for the Power Circuits course in the Electrical Engineering Technology program at Alfred State College (Fall 2026).

The design includes lighting and power layouts, connected and demand load calculations, a three-phase rooftop HVAC unit, two panelboards with phase-balanced schedules, conductor and breaker sizing, voltage drop, grounding and bonding, NEC compliance references, technical specifications, and a bill of quantities with a cost estimate.

<p align="center">
  <img src="images/details/E-201-detail.png" width="90%" alt="Detail of sheet E-201, the power plan">
</p>

## Drawing Set

Drawn and plotted in AutoCAD 2027. Click a sheet to open it full size, or download the [full drawing set (PDF)](drawings/Drawing_Set_A-101_to_E-301.pdf).

| A-101 Floor Plan | E-101 Lighting Plan | E-201 Power Plan | E-301 Single-Line Diagram |
|:---:|:---:|:---:|:---:|
| [<img src="images/sheets/A-101.png" width="200" alt="Sheet A-101 floor plan">](drawings/A-101.pdf) | [<img src="images/sheets/E-101.png" width="200" alt="Sheet E-101 lighting plan">](drawings/E-101.pdf) | [<img src="images/sheets/E-201.png" width="200" alt="Sheet E-201 power plan">](drawings/E-201.pdf) | [<img src="images/sheets/E-301.png" width="200" alt="Sheet E-301 single-line diagram and panel schedules">](drawings/E-301.pdf) |
| Room layout, furniture, NEC 110.26 working space | 32 LED fixtures, switching, exit and emergency lighting | Receptacles, dedicated outlets, labeled homeruns, RTU-1 | Service to branch circuits, plus MDP and LP-1 schedules |

<p align="center">
  <img src="images/details/E-301-detail.png" width="90%" alt="Detail of the E-301 single-line diagram">
</p>

## Design at a Glance

| Item | Design |
|---|---|
| Building | 1,585 sq ft single-story office, 14 rooms, business occupancy |
| Service | 208Y/120 V, 3-phase, 4-wire, 125 A, 4 #1 Cu |
| Load | 27,450 VA connected, 31,090 VA demand = 86.3 A (69% of service) |
| Panels | MDP: 125 A main, 30 spaces, 22 kA series rated. LP-1: 100 A main lugs only, 42 circuits, isolated neutral |
| Feeder to LP-1 | 100 A, 4 #3 + #8 G in 1-1/4" EMT, 0.43% voltage drop |
| Three-phase load | RTU-1, 5-ton packaged rooftop unit: MCA 29 A, MOCP 40 A, #10 Cu on a 40 A 3-pole HACR breaker, 60 A NEMA 3R disconnect |
| Lighting | 32 LED fixtures, 0-10 V dimming, occupancy sensors: 0.57 W/sq ft vs. 0.64 W/sq ft allowed |
| Voltage drop | Every circuit under 3% branch / 5% total. Worst case 2.71% total |
| Phase balance | LP-1 6.7%, MDP 7.6% (about 0.1% voltage unbalance) |
| Wiring method | EMT for service, feeders, homeruns and exposed or rooftop work. MC cable above ceilings |
| Grounding | Water pipe, concrete-encased electrode and two ground rods. #6 Cu GEC. Main bonding jumper at the MDP only |

## Key Engineering Decisions

- **Two panels in a small building.** Heavy loads (RTU, water heater) stay on the MDP; lighting and receptacles go on a centrally located LP-1. That keeps branch runs short, keeps motor starts from sagging the voltage at the computers, and avoids crowding 30+ homeruns into a 6 x 7 ft electrical room.
- **Upsizing circuit R7 past the code minimum.** The 85 ft run passed ampacity on #12 but had 3.36% voltage drop. I upsized it and its equipment ground to #10 (NEC 250.122(B)), bringing it to 2.11%.
- **Isolated neutral at LP-1.** Neutral and ground are bonded once, at the service (250.24(A)(5)). Downstream they stay separate (250.142(B)), so neutral current never rides the ground path.
- **Neutral counted as a current-carrying conductor.** Computer loads produce third harmonics that add on the shared neutral, so the feeder neutral is full size and derated (310.15(E)(3)).
- **3/4" EMT minimum.** Homeruns carrying three circuits would fill 1/2" conduit to 76 to 98% of its allowable fill. 3/4" makes the pull easier and protects the insulation, for under 1% added cost.
- **Demand load higher than connected load.** The building is too small for receptacle demand factors and heats with gas. The efficient LEDs fall below the NEC's 1.3 VA/sq ft lighting minimum, so the code's adders outweigh any discounts.

<p align="center">
  <img src="images/slides/connected-vs-demand.png" width="80%" alt="Waterfall chart from connected load to demand load">
</p>

## Calculations

Every number traces back to a calculation. The [design workbook](calculations/PC_Design_Workbook.xlsx) has 16 sheets of live formulas: lighting (lumen method), receptacles, load calculation, panel schedules, conductors and breakers, voltage drop, conduit fill, grounding, an NEC checklist, and the BOQ. Key calculations were also worked by hand ([hand calculations, PDF](calculations/Hand_Calculations.pdf)).

| RTU-1 sizing by hand | R7 voltage drop and upsize |
|:---:|:---:|
| <img src="images/slides/rtu-hand-calc.png" width="420" alt="Slide with the hand calculation of RTU-1 MCA, MOCP and wire size"> | <img src="images/slides/r7-voltage-drop.png" width="420" alt="Slide with the hand calculation of R7 voltage drop"> |

## Presentation

Presented to the class on December 8, 2026. It included a live audience exercise sizing the rooftop unit from its nameplate, and field input from a working electrician on what engineers forget about installation and maintenance. [Slides (PDF)](presentation/Commercial_Office_Electrical_Design.pdf) · [PowerPoint](presentation/Commercial_Office_Electrical_Design.pptx)

| | |
|:---:|:---:|
| <img src="images/slides/title.png" width="420" alt="Title slide"> | <img src="images/slides/power-plan.png" width="420" alt="Power plan slide"> |
| <img src="images/slides/single-line.png" width="420" alt="Single-line diagram slide"> | <img src="images/slides/future-capacity.png" width="420" alt="Future capacity slide"> |

## Repository Contents

```
├── drawings/
│   ├── Drawing_Set_A-101_to_E-301.pdf   full plotted set
│   ├── A-101.pdf  E-101.pdf  E-201.pdf  E-301.pdf
│   └── PC_All_Sheets.dwg / .dxf          AutoCAD source
├── calculations/
│   ├── PC_Design_Workbook.xlsx           all calculations, schedules and BOQ
│   └── Hand_Calculations.pdf             hand-worked feeder, RTU and voltage drop calcs
├── report/
│   ├── Final_Report.pdf                  full design report (16 sections)
│   └── Technical_Specifications.pdf/.docx  CSI Division 26 short-form specs
├── presentation/
│   └── Commercial_Office_Electrical_Design.pdf/.pptx
└── images/                               pictures used in this README
```

## Tools and Standards

- **NEC 2023 (NFPA 70)**, IBC for life safety, ASHRAE 90.1 for lighting power
- **AutoCAD 2027** for drafting and plotting
- **Microsoft Excel** for the calculation workbook and BOQ
- **PowerPoint** for the presentation
- **AI assistance (Claude)** helped build the calculation workbook, generate the starting drawing files, and review the design against the code. I checked the calculations by hand, edited and plotted the drawings, and presented and defended the design myself.

## What I Learned

- Code minimums are where engineering starts, not where it ends. The R7 upsize and the 3/4" conduit minimum were judgment calls, not requirements.
- A drawing is an instruction to the person installing it. Labeled homeruns, drawn clearances and simple diagrams save time in the field.
- Talking to electricians changed my design: stranded wire in raceways, realistic labor rates, and box fill all came from field feedback.

## Author

**Josh Tackentien**, B.S. Electrical Engineering Technology, Alfred State College
[LinkedIn](https://www.linkedin.com/in/joshua-tackentien)

Lighting fixture data was contributed by my original lab partner, James. I completed the rest of the design, the drawings, the report and the presentation.

*This is an academic design project. It is not a stamped engineering document and should not be used for construction.*
