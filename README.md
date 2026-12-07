# MROBF

[View the project on Rodrigo Gallardo’s website](https://www.rodrigogallardo.com/mrobf) · [Grasshopper definition](<grasshopper/FINAL%20SHAPE%20OPTIMIZED%20TRUSS.gh>)

The project uses structural optimization to shape a concrete beam and augmented reality to guide excavation of its mold in earth. The reusable formwork was tested by casting a beam and scanning the cured result.

![Beam form study alongside the concrete casting process.](images/mrobf-model-and-cast-still.webp)

The design archive contains several Grasshopper truss studies. The portfolio documents the connection between the selected profile, excavation, casting, and the scan. [ACADIA project entry](https://2026.acadia.org/schedule/?paper=335)

## Weighting the beam objectives

The `Expression` component combines three objectives. Each weight has its own slider, so the relative emphasis can change without rewiring the optimizer.

```text
J1*W1 + J2*W2 + J3*W3
```

| Component output | Connected input |
| --- | --- |
| `Number Slider` | `Expression · Variable W1` |
| `Expression · Result` | `Radical · Objective` |

The file records Karamba3D, Radical, MOO, Pufferfish, NGon, Kangaroo2, and Wombat. Before running MOO, set its `Directory` panel to a local output folder. That panel was cleared for publication. This is the archived optimization study. The fabrication drawings and casting sequence are on the project page.

**Research and design** · Rodrigo Gallardo. **Advisors** · Caitlin Mueller and Takehiko Nagakura. **Fabrication** · Mario Medina Vilela and Joaquin Tobar. **Support** · Hines Keeland Fabrication Lab and Morningside Academy for Design.

## Casting materials and equipment

| Item | Use |
| --- | --- |
| Earth formwork | The beam cavity is excavated directly in the forming bed. |
| Concrete | Cast in the excavated cavity to produce the beam. |
| Augmented-reality headset | Registers the excavation guide to the forming bed. |
| 3D scanning equipment | Records the cured beam for comparison with the design geometry. |
