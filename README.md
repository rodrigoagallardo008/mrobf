# MROBF

An optimized concrete beam was cast in an excavated earth mold. Augmented reality guided the excavation, and a scan of the cured beam recorded where the cast differed from the design.

![Beam form study alongside the concrete casting process.](images/mrobf-model-and-cast-still.webp)

## Beam optimization

[Grasshopper definition](<grasshopper/FINAL%20SHAPE%20OPTIMIZED%20TRUSS.gh>). Three sliders weight the objectives in the `Expression` component.

```text
J1*W1 + J2*W2 + J3*W3
```

The graph records Karamba3D, Radical, MOO, Pufferfish, NGon, Kangaroo2, and Wombat. Set MOO’s `Directory` panel to a local output folder before running.

**Casting setup** · Earth formwork, concrete, AR headset, and 3D scanner. [ACADIA paper entry](https://2026.acadia.org/schedule/?paper=335)

[Portfolio](https://www.rodrigogallardo.com/mrobf)

**Research and design** · Rodrigo Gallardo. **Advisors** · Caitlin Mueller and Takehiko Nagakura. **Fabrication** · Mario Medina Vilela and Joaquin Tobar. **Support** · Hines Keeland Fabrication Lab and Morningside Academy for Design.
