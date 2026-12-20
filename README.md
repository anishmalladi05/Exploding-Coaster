# Exploding Coaster

A prank coaster that "explodes" when you pick your drink up. It's one print-in-place piece made of **5 hinged flaps** held under tension by a **rubber band**. You add the rubber band in the middle of the print with a **pause at a layer**, so it ends up trapped inside the coaster.

---

## How it works
- The coaster is a single print-in-place part with **5 hinged flaps**.
- A **rubber band** is trapped inside during the print and keeps tension on the flaps.
- **Ridges** hold the flaps down until it's set off, and then the rubber band pops them all open at once. 💥

---

## Bill of Materials

| # | Item | Qty | Link | Price (USD) |
|---|------|-----|------|-------------|
| 1 | PLA filament (Bambu PLA Matte, or any PLA) | small amount | [Bambu Lab](https://us.store.bambulab.com/products/pla-matte) | ~$20 / spool |
| 2 | Rubber band | 1 | [Amazon](https://www.amazon.com/dp/B0BNHYG2SX) | ~$6 / pack |
| | **Total (parts)** | | | **~$26** |
| — | 3D printer (tool – I used a Bambu Lab A1 mini) | 1 | [Bambu Lab](https://bambulab.com/en-us/a1-mini) | ~$200 |

*Prices are approximate. The BOM is also in [`BOM.CSV`](BOM.CSV).*

---

## Files
```
CAD/
├── Popper.f3d    → Fusion 360 source
├── Popper.step   → STEP (any CAD program)
└── Popper.stl    → ready to print
```

---

## Print settings
| Setting | Value |
|---------|-------|
| Material | PLA |
| Nozzle | 0.4 mm |
| Layer height | 0.2 mm (standard 0.4 mm-nozzle profile) |
| Supports | None (the hinges are print-in-place) |
| Pause | **Layer 33** (see below) |

> ⚠️ Don't scale the model. The hinges are print-in-place, so scaling changes the tolerances and the joints may fuse.

---

## Assembly instructions
1. **Slice `CAD/Popper.stl`** with the settings above.
2. **Add a pause at layer 33.** In Bambu Studio, use the layer slider on the right, go to layer 33, right-click and choose **Add Pause**. It should look like this:

   <img width="294" height="567" alt="Pause at layer 33" src="https://github.com/user-attachments/assets/174eaf96-06fe-451e-abe9-a1ee4175436f" />

3. **Start the print.** When the printer pauses, **insert the rubber band** into the model. Keep your fingers away from the hot nozzle.
4. **Resume the print.** The rest of the layers print over the rubber band and lock it in.
5. **Remove it carefully.** The flaps are under tension, so flex the plate gently and don't yank it off.
6. **Free the hinges.** Bend each flap a few times so it moves smoothly.
7. **Set it up** and wait for someone to trigger it!

---

## Demo
https://youtu.be/7JiWpkUAA4M

---

## Images
<img width="699" height="902" alt="Exploding Coaster" src="https://github.com/user-attachments/assets/7bba0990-7d49-4161-9a17-3165f15078a2" />
