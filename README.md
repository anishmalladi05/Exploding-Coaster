# Exploding Coaster

A prank coaster that springs apart. It's a single print-in-place part with five hinged flaps and a rubber band that gets trapped inside during the print. I started with the flap mechanism on its own, and once it worked I added ridges and turned it into a coaster.

![Exploding Coaster 3D model render](images/Exploding%20Coaster%20Render.webp)

*Render of the 3D model with all five flaps open.*

## How it works

- The five flaps are hinged and print already assembled.
- A rubber band is inserted partway through the print by pausing at a set layer. Once the print finishes, the band is locked inside and keeps tension on the flaps.
- Ridges hold the flaps down until the coaster is set off, then the rubber band snaps them all open at once.

## Bill of Materials

| Item | Qty | Source | Price (USD) |
|------|-----|--------|-------------|
| PLA filament (Bambu PLA Matte) | small amount | [Bambu Lab](https://us.store.bambulab.com/products/pla-matte) | ~$20 / spool |
| Rubber bands | 1 | [Amazon](https://www.amazon.com/dp/B0BNHYG2SX) | ~$6 / pack |
| **Total** | | | **~$26** |

Tool used: Bambu Lab A1 mini ([link](https://bambulab.com/en-us/a1-mini)). The BOM is also in [`BOM.CSV`](BOM.CSV).

## Files

- `CAD/Popper.f3d` - Fusion 360 source
- `CAD/Popper.step` - STEP
- `CAD/Popper.stl` - print-ready file

## Print settings

| Setting | Value |
|---------|-------|
| Material | PLA |
| Nozzle | 0.4 mm |
| Layer height | 0.2 mm (standard profile) |
| Supports | None |
| Pause | Layer 33 |

Print at 100% scale. The hinges are print-in-place, and scaling changes the clearances enough that they can fuse. Getting these clearances right took me several test prints.

## Assembly

1. Slice `CAD/Popper.stl` with the settings above.
2. Add a pause at layer 33. In Bambu Studio, drag the layer slider to layer 33, right-click and choose **Add Pause**:

   <img width="294" height="567" alt="Pause at layer 33" src="https://github.com/user-attachments/assets/174eaf96-06fe-451e-abe9-a1ee4175436f" />

3. Start the print. When it pauses, insert the rubber band, keeping your hands clear of the nozzle.
4. Resume the print. The remaining layers print over the band and lock it in.
5. Remove it from the plate carefully. The flaps are under tension.
6. Flex each flap a few times so the hinges move freely.

## Demo

https://youtu.be/7JiWpkUAA4M

## Images

<img width="699" height="902" alt="Exploding Coaster" src="https://github.com/user-attachments/assets/7bba0990-7d49-4161-9a17-3165f15078a2" />
