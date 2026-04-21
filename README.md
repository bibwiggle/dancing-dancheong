# Dancing Dancheong

A kinetic sculpture that animates traditional Korean decorative painting (단청) through motion and contemporary technology. The work reinterprets historically static architectural ornaments as dynamic mechanical art.

[Project documentation and video](https://dokidesigns.com/dancingdancheong)

## Concept

단청 (dancheong) is a traditional system of decorative painting applied to Korean wooden architecture — characterized by bold geometric and floral patterns in vivid color. This sculpture translates those classical visual patterns into layered mechanical motion, exploring how a historical visual language evolves within a contemporary technological system.

## How It Works

The sculpture uses a three-axis mechanical system:

- Pairs of bevel gears, each independently motor-driven
- Nested rods of varying thicknesses
- Calibrated gear ratios for proper torque and mechanical advantage
- Layered dancheong patterns that glide and spin in coordinated motion

Achieving the right "alive" quality of movement required multiple prototypes and iteration on motor wiring, gear ratios, and electrical stability.

## Hardware

| Component | Details |
|---|---|
| Microcontroller | Arduino Pro Micro |
| Motion | Stepper motors + drivers |
| Signal routing | Multiplexers |
| Structure | 3D printed parts (Fusion 360) |
| Finish | Spray paint, graphite powder, primer, protective coating |

## Repository Contents

```
fusion360/
  thesis prototype v3.f3z   — CAD model, iteration 3
  thesis prototype v4.f3z   — CAD model, iteration 4 (final)
```

## Tools

- [Fusion 360](https://www.autodesk.com/products/fusion-360) — mechanical design and 3D modeling
- [Arduino](https://www.arduino.cc/) — microcontroller firmware
- 3D printer — structural components
