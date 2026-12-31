# CAD-Based-Comparative-Analysis-of-Lattice-Structures
# CAD-Based Design and Comparative Analysis of Lattice Structures

**Simple Cubic (SC) vs Octet-Truss**

*A CAD-Based Comparative Study of Geometric Characteristics and Material Utilization*

---

## 1. Introduction

Lattice structures are three-dimensional cellular architectures made up of interconnected struts and nodes. They are increasingly being investigated in modern engineering because they provide opportunities to control geometry, material distribution, and structural characteristics.

Unlike conventional solid components, lattice structures distribute material through a network of interconnected members. Their geometric architecture influences parameters such as solid volume, surface area, relative density, and manufacturing complexity.

The development of Additive Manufacturing (AM), particularly Fused Deposition Modelling (FDM), has made the fabrication of complex cellular geometries more accessible.

This project presents a CAD-based comparative study of two lattice architectures:

- Simple Cubic (SC)
- Octet-Truss

The study investigates their geometric characteristics and material utilization under common nominal design conditions.

## 2. Why These Two Lattice Structures?

Simple Cubic and Octet-Truss were selected because they represent two different approaches to arranging interconnected members in three-dimensional space.

**Simple Cubic (SC)** represents a relatively simple architecture with straight members arranged along three mutually perpendicular directions.

**Octet-Truss** represents a more interconnected three-dimensional architecture consisting of straight and diagonal members arranged in an octahedral-tetrahedral configuration.

The selection of these architectures provides an opportunity to investigate how differences in:

- Member arrangement
- Connectivity and junction configuration
- Geometric complexity
- Material distribution
- Surface area and solid volume

affect their geometric characteristics.

By maintaining the same nominal envelope and strut diameter, the two architectures can be compared using a common set of design parameters.

This comparison is relevant to additive manufacturing research because lattice geometry influences material requirements and may introduce different fabrication considerations.

**The purpose is to investigate geometric differences, not to assume that either architecture is mechanically or technologically superior.**

## 3. Research Problem

Different lattice architectures can exhibit different geometric characteristics even when designed within the same nominal envelope and with the same nominal strut diameter.

Differences in member arrangement and connectivity may influence solid volume, surface area, relative density, and potential manufacturing complexity.

A comparative geometric investigation is therefore required to understand these differences before proceeding towards fabrication and mechanical evaluation.

### Research Question

**How do Simple Cubic and Octet-Truss lattice architectures differ in geometric characteristics and material utilization when designed within the same nominal envelope and with the same nominal strut diameter?**

## 4. Project Objectives

- Develop Simple Cubic and Octet-Truss CAD models using Autodesk Fusion 360.
- Maintain a common nominal envelope of 300 × 300 × 300 mm.
- Maintain a nominal strut diameter of 1.0 mm.
- Identify and compare straight and diagonal member arrangements.
- Extract solid volume and surface area from CAD models.
- Calculate relative density and void fraction.
- Compare geometric material utilization.
- Establish a foundation for future FDM fabrication and mechanical testing.

## 5. Lattice Architectures

### A. Simple Cubic (SC)

The Simple Cubic lattice is a periodic architecture consisting of interconnected straight members arranged along three mutually perpendicular directions.

**Geometric characteristics:**

- Straight members along the principal X, Y, and Z directions.
- No diagonal members in the current model.
- Relatively simple member arrangement.
- Interconnected members forming a three-dimensional grid.

**Potential advantages:**

- Simple geometric configuration.
- Comparatively straightforward CAD modelling and inspection.
- Convenient baseline for geometric comparison.

**Potential limitations:**

- Direction-dependent mechanical behaviour may occur.
- Mechanical performance depends on loading direction and junction geometry.

![Simple Cubic Lattice](Images/SC_Isometric_View.png)

*Figure 1: CAD model of the Simple Cubic lattice structure.*

### B. Octet-Truss

The Octet-Truss is a three-dimensional lattice architecture based on an interconnected octahedral-tetrahedral arrangement.

**Geometric characteristics:**

- Contains both straight and diagonal members.
- More complex three-dimensional connectivity.
- Multiple interconnected junctions.
- More complex member arrangement than the current SC model.

**Potential advantages:**

- Three-dimensional interconnected architecture.
- Provides opportunities to investigate different load-transfer mechanisms.
- Relevant to research on lightweight cellular structures.

**Potential limitations:**

- More complicated CAD geometry.
- Diagonal members and junctions may introduce manufacturing challenges.
- Thin members may be difficult to fabricate accurately using FDM.

![Octet-Truss Lattice](Images/Octet_Truss_Isometric_View.png)

*Figure 2: CAD model of the Octet-Truss lattice structure.*

*Note: These are general architectural characteristics. They do not represent experimentally established performance results for the current models.*

## 6. Design Parameters

Both lattice models were developed using Autodesk Fusion 360.

| Parameter | Simple Cubic | Octet-Truss |
|---|---:|---:|
| Envelope length | 300 mm | 300 mm |
| Envelope width | 300 mm | 300 mm |
| Envelope height | 300 mm | 300 mm |
| Nominal strut diameter | 1.0 mm | 1.0 mm |
| Straight member length | 100 mm | 100 mm |
| Diagonal member length | Not applicable | 70.711 mm |

The common nominal envelope and strut diameter provide a basis for comparing the two architectures.

## 7. CAD Modelling and Analysis Workflow

The project follows a systematic geometry-first comparative workflow, beginning with lattice architecture selection and progressing towards CAD-based analysis and future additive manufacturing evaluation.

```mermaid
flowchart TD
    A([Start]) --> B["1. Selection of Lattice Architectures"]
    B --> C["2. CAD Modelling in Autodesk Fusion 360"]
    C --> D["3. Define Common Design Parameters"]
    D --> E["4. Geometric Inspection"]
    E --> F["5. CAD Property Extraction"]
    F --> G["6. Comparative Calculations"]
    G --> H["7. Result Interpretation"]

    H --> I{"Geometry and CAD Data Validated?"}
    I -->|No| J["Review Geometry, Units and CAD Properties"]
    J --> E

    I -->|Yes| K["Validated Geometric Comparison"]
    K --> L["8. Future Manufacturing Evaluation"]
    L --> M["STL Export and Slicing"]
    M --> N["FDM Fabrication"]
    N --> O["Printability and Dimensional Assessment"]
    O --> P["Future Mechanical Testing"]
    P --> Q([Final Comparative Evaluation])
```

### Workflow Description

| Stage | Activity | Expected Output |
|---|---|---|
| 1 | Architecture Selection | SC and Octet-Truss selected |
| 2 | CAD Modelling | 3D lattice models |
| 3 | Design Parameter Definition | Common nominal design parameters |
| 4 | Geometric Inspection | Member arrangement and connectivity |
| 5 | CAD Property Extraction | Volume, area, mass and body count |
| 6 | Comparative Calculations | Relative density, void fraction and SA/V |
| 7 | Result Interpretation | Preliminary geometric comparison |
| 8 | Future Manufacturing Evaluation | STL, FDM fabrication and testing |

### Step 1: Architecture Selection

Selected Simple Cubic and Octet-Truss as two geometrically different lattice architectures.

### Step 2: CAD Modelling

Created the two lattice geometries using Autodesk Fusion 360.

### Step 3: Design Parameter Definition

Maintained a common nominal envelope and nominal strut diameter.

### Step 4: Geometric Inspection

Identified the member arrangements in both models:

- Straight members in the Simple Cubic model.
- Straight and diagonal members in the Octet-Truss model.

### Step 5: CAD Property Extraction

Collected the following properties from Fusion 360:

- Solid volume
- Surface area
- Physical material assignment
- Assigned material density
- CAD-reported mass
- Number of bodies

### Step 6: Comparative Calculations

Calculated relative density, void fraction, and surface-area-to-volume ratio.

### Step 7: Result Interpretation

Compared the geometric characteristics and preliminary material-utilization indicators.

### Step 8: Future Manufacturing Evaluation

The next phase will involve STL export, slicing, FDM fabrication, and printability assessment.

## 8. Mathematical Calculations

### A. Envelope Volume

The nominal envelope volume is calculated as:

`V_e = L × W × H`

For both models:

`V_e = 300 × 300 × 300`

`V_e = 27,000,000 mm³`

### B. Relative Density

Relative density represents the ratio of solid material volume to total envelope volume.

`Relative Density (%) = (V_s / V_e) × 100`

Where:

- `V_s` = Solid volume
- `V_e` = Envelope volume

### C. Void Fraction

`Void Fraction (%) = 100 − Relative Density (%)`

### D. Surface-Area-to-Volume Ratio

`SA/V = Surface Area / Solid Volume`

Unit: `mm⁻¹`

### E. Total Strut Length

For members grouped by length:

`L_total = N_s × L_s + N_d × L_d`

Where:

- `N_s` = Number of straight members
- `L_s` = Straight member length
- `N_d` = Number of diagonal members
- `L_d` = Diagonal member length

Final total strut length will be calculated after independent verification of member counts.

## 9. Preliminary Comparative Results

The following values are based on the current Fusion 360 CAD property readings.

| Parameter | Simple Cubic | Octet-Truss |
|---|---:|---:|
| Envelope volume (mm³) | 27,000,000 | 27,000,000 |
| Solid volume (mm³) | 1,135,000 | 2,378,000 |
| Surface area (mm²) | 491,300 | 1,067,000 |
| Relative density (%) | 4.2037 | 8.8074 |
| Void fraction (%) | 95.7963 | 91.1926 |
| Surface area / solid volume (mm⁻¹) | 0.4329 | 0.4487 |
| CAD physical material | Steel | Steel |
| CAD-assigned density (g/mm³) | 0.008 | 0.008 |
| CAD-reported mass (g) | 8,905.856 | 18,667.608 |
| Number of bodies | 1 | 37 |

### Initial Observations

1. The Octet-Truss model has approximately 2.095 times the reported solid volume of the Simple Cubic model.
2. The Octet-Truss model has a higher reported surface area.
3. The Simple Cubic model has a lower calculated relative density.
4. The Octet-Truss model has a slightly higher surface-area-to-volume ratio.
5. Both models share the same nominal envelope and nominal strut diameter.

### Interpretation

The preliminary CAD readings indicate differences in geometric material distribution between the two architectures.

The Simple Cubic model has a lower reported solid volume and relative density, while the Octet-Truss model has higher reported solid volume and surface area.

These observations describe the current CAD geometry only. They do not establish differences in mechanical strength, stiffness, energy absorption, or actual FDM material consumption.

### CAD Property Screenshots

The following screenshots document the preliminary property readings collected from Fusion 360.

![Simple Cubic CAD Properties](Images/SC_Properties.png)

*Figure 3: Preliminary CAD properties of the Simple Cubic model.*

![Octet-Truss CAD Properties](Images/Octet_Properties.png)

*Figure 4: Preliminary CAD properties of the Octet-Truss model.*

### Data Validation Note

The reported solid volumes and surface areas are preliminary CAD measurements. They require independent validation of geometry, units, body selection, and junction construction.

Fusion 360 currently assigns Steel to both models. Consequently, the reported masses are Steel-based CAD values. They must not be interpreted as PLA printing masses.

## 10. Advantages of the Study

- Common nominal envelope for both architectures.
- Common nominal strut diameter.
- CAD-based geometric comparison.
- Investigation of different member arrangements.
- Quantitative comparison of solid volume and surface area.
- Foundation for future additive manufacturing research.
- Scope for extension into mechanical testing and geometric optimization.

## 11. Limitations

The current study has the following limitations:

1. The investigation is primarily based on CAD geometry.
2. Solid volumes and surface areas require independent validation.
3. Final strut counts and node counts have not yet been verified.
4. Total strut length calculations are pending verified member counts.
5. Experimental FDM fabrication has not yet been completed.
6. Compression testing has not been performed.
7. Validated Finite Element Analysis (FEA) has not been performed.
8. Manufacturing defects and dimensional deviations have not been investigated.
9. Only one nominal strut diameter and one nominal envelope are currently considered.

Therefore, the preliminary results should not be used to claim mechanical superiority of either architecture.

## 12. Potential Engineering Applications

Lattice structures are being explored in several engineering fields.

| Engineering Field | Potential Applications |
|---|---|
| Aerospace | Lightweight structural components |
| Automotive | Weight-reduction components and structural cores |
| Biomedical | Porous implants and bone scaffolds |
| Mechanical Engineering | Lightweight and energy-absorbing components |
| Additive Manufacturing | Complex cellular structures |
| Product Design | Material-efficient structural designs |

The suitability of a lattice architecture for any application depends on its mechanical properties, material selection, manufacturing quality, and operating requirements. These applications are broader research contexts, not validated applications of the current models.

## 13. Future Scope

### Additive Manufacturing

- Export both CAD models into STL format.
- Evaluate printability using an appropriate slicer.
- Fabricate both architectures using FDM.
- Compare actual filament consumption and print time.
- Investigate support requirements and dimensional accuracy.
- Examine defects in thin struts and junctions.

### Mechanical Evaluation

- Conduct compression testing.
- Obtain load-displacement curves.
- Calculate compressive strength and stiffness.
- Compare energy absorption.
- Investigate failure mechanisms.

### Further Research

- Study different strut diameters.
- Investigate different relative-density levels.
- Compare additional lattice architectures.
- Perform Finite Element Analysis.
- Explore sustainable materials for additive manufacturing.
- Investigate material-efficient structural optimization.

## 14. Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Autodesk Fusion 360 | CAD modelling and geometric inspection |
| STL | 3D printing model format |
| DXF | 2D geometry reference |
| Microsoft Excel | Comparative calculations and charts |
| FDM 3D Printing | Proposed future fabrication |

## 15. Repository Structure

```text
CAD-Based-Comparative-Analysis-of-Lattice-Structures/
│
├── README.md
│
├── CAD_Models/
│   ├── Simple_Cubic/
│   │   ├── SC_Model.f3d
│   │   └── SC_Model.stl
│   │
│   └── Octet_Truss/
│       ├── Octet_Truss_Model.f3d
│       └── Octet_Truss_Model.stl
│
├── CAD_References/
│   └── Lattice_Orthographic_References_2D.dxf
│
├── Images/
│   ├── SC_Isometric_View.png
│   ├── Octet_Truss_Isometric_View.png
│   ├── SC_Properties.png
│   └── Octet_Properties.png
│
├── Data/
│   └── CAD_Measurements.csv
│
├── Methodology/
│   └── Measurement_Workflow.md
│
└── Results/
    └── Preliminary_Comparison.md
```

*The directory structure represents the planned repository organisation. Include only files that have actually been created and verified.*

## 16. Project Status

- [x] Selection of lattice architectures.
- [x] Simple Cubic CAD model prepared.
- [x] Octet-Truss CAD model prepared.
- [x] Nominal design parameters recorded.
- [x] Preliminary CAD properties collected.
- [x] Relative density calculated.
- [x] Preliminary comparison data organised in Excel.
- [ ] Independent geometry and volume validation.
- [ ] Final member and node count verification.
- [ ] Final total strut length calculation.
- [ ] FDM printability assessment.
- [ ] Experimental fabrication.
- [ ] Mechanical testing.
- [ ] Final comparative evaluation.

## 17. Conclusion

This project presents a preliminary CAD-based geometric comparison of Simple Cubic and Octet-Truss lattice structures.

Both architectures were modelled using the same nominal envelope and nominal strut diameter. Their preliminary CAD properties were used to investigate differences in solid volume, surface area, relative density, and void fraction.

The initial results indicate that the two architectures have different geometric material distributions. However, independent validation and experimental investigation are required before drawing conclusions about manufacturing performance or mechanical behaviour.

The project establishes a foundation for further research involving FDM fabrication, printability assessment, mechanical testing, and sustainable material utilization.

## 18. References and Further Reading

The literature review will be developed around the following research areas:

- Cellular solids and lattice architecture design.
- Simple Cubic and Octet-Truss lattice geometries.
- Additive manufacturing of lattice structures.
- FDM fabrication of cellular geometries.
- Relative density and mechanical behaviour of cellular materials.
- Geometric optimization for material-efficient manufacturing.

Specific research papers and bibliographic details will be added after reviewing and verifying the relevant publications.

---

**Project Domain:** Mechanical Engineering | Smart Manufacturing | Additive Manufacturing

**CAD Software:** Autodesk Fusion 360

**Project Focus:** Geometric Comparison and Material Utilization of Lattice Structures
