# 03 – Materials

## Typical properties

| Material | Strength (MPa) | E (GPa) | ρ (g/cm³) | E/ρ |
|---|---|---|---|---|
| Forged carbon, industrial (Hexcel HexMC-i) | ~300 (ultimate, tension) | ~38 | ~1.5 | ~25 |
| Forged carbon, DIY (chopped tow + liquid epoxy) | ~190 (ultimate) | ~35 | 1.50 | ~24 |
| 17-4PH H900 | ~1260 (yield) | ~197 | ~7.8 | ~25 |
| 316 annealed | ~205 (yield) | ~193 | ~8.0 | ~24 |
| Ti-6Al-4V | ~880 (yield) | ~114 | ~4.43 | ~26 |
| 6061-T6 | ~275 (yield) | ~69 | 2.70 | ~26 |

Sources: [Hexcel HexMC-i datasheet](https://hexcel.com/wp-content/uploads/2025/12/HexMCi_C_2000_M77_RA_DataSheet_updatedOctober20.pdf), [Easy Composites tests](https://www.easycomposites.co.uk/learning/mechanical-properties-of-forged-carbon-fibre), [Atlas Steels 17-4PH](https://atlassteels.com.au/wp-content/uploads/2021/07/Stainless-Steel-630-17-4PH-Grade-Data-Sheet-28-04-21.pdf), [Alloys International 316L](https://alloysintl.com/inventory/stainless-steel/stainless_steel316L/). Typical values only.

Specific stiffness (E/ρ) is almost the same for all of them. A light material only saves mass if the geometry allows **thicker walls**. On a bearing shaft the outer diameter is fixed by the bearings and the inner diameter by whatever passes through the middle, so the wall can't grow. With the same geometry, a forged carbon shaft is about **5× less stiff** than steel.

## Forged (chopped) carbon fibre for a bearing shaft

Forged carbon is attractive for its mass, but the shaft's critical interfaces don't suit it:

- **Bearing seats.** Fits creep and relax in composite, and moisture swelling of carbon/epoxy (0.2–0.53 % strain per 1 % absorbed moisture, [NASA NEPP](https://nepp.nasa.gov/DocUploads/685BBAF6-425A-4C8A-B625D843DB2A1CC0/Swelling-and-Shrinkage-3.pdf)) can exceed a whole IT7 tolerance band.
- **Fine preload threads.** Thread crests made of short fibre and resin chip under repeated adjustment. Bolted CFRP–steel joints lost **8–11 % of preload in 28 days at room temperature and ~35 % at 80 °C** ([thesis](https://www.uppsatser.se/uppsats/1b936e17b5/)).
- **Seal track.** It can't reach the 45–60 HRC that lip seals need (see [02](02-shaft-seals.md)).
- **Scatter.** Modulus varies by up to ±20 % even within one specimen ([Feraboli et al.](https://www.researchgate.net/publication/249354753_Modulus_Measurement_for_Prepreg-based_Discontinuous_Carbon_FiberEpoxy_Systems)). Tension–tension fatigue costs about 10 % of strength per decade of cycles ([Int. J. Fatigue 2022](https://www.sciencedirect.com/science/article/pii/S0142112322001517)).

Industry consistently uses **metal where the bearing, thread and seal sit, and composite only in the structural body** between them. Examples are carbon drive shafts, bicycle bottom brackets and hubs, and HexMC automotive parts with moulded-in inserts ([CompositesWorld](https://compositesworld.com/news/hexcel-molding-compound-enables-high-volume-zero-waste-process)). Once a metal sleeve carries the seats, thread and seal track, the mass saving over a titanium shaft becomes small.

As a rough screening rule, a forged carbon body is only plausible if the working stress in the shaft, with safety factor included, is below roughly **30–50 MPa**.

## A composite outer housing

The outer housing (the part bonded into the hull) is a better candidate for composite than the shaft. It is larger, loaded more in compression, and can be laminated into the hull. The bearing seats should still be metal, for example a bonded and keyed titanium or stainless cartridge.

## Titanium as the lightweight metal option

Ti-6Al-4V weighs about 56 % as much as stainless. It is practically immune to seawater, galvanically compatible with carbon fibre, and less aggressive to aluminium than stainless ([NATO STO](https://www.sto.nato.int/publications/STO%20Meeting%20Proceedings/STO-MP-AVT-373/MP-AVT-373-09P.pdf)). Its drawback is that it can't reach seal-track hardness without a coating (nitriding, PVD, hard anodising) or a hardened wear sleeve.

## Illustrative mass comparison

For a hollow cylinder of 150/110 mm diameter and 100 mm length (~817 cm³):

| Material | Mass |
|---|---|
| Stainless steel | ~6.45 kg |
| Ti-6Al-4V | ~3.62 kg |
| 7075 aluminium | ~2.30 kg |
| Forged carbon | ~1.23 kg |
