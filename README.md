# First-Wall Thermo-Mechanical Screening

Plane-strain finite-element solution of a plasma-facing tile. Steady heat conduction is solved first; the resulting temperature field is then used for two stress estimates: (1) the simple fully-constrained thermal stress and (2) a linear-elastic structural solve that yields the von Mises stress.

## Geometry and boundary conditions
- Tile: 50 mm (length) × 8 mm (thickness)
- Plasma-side heat flux: 1 MW/m² (top face)
- Rear-face convection to 400 K coolant (h = 5000 W/m²·K)
- Structural supports (von Mises case): left face fixed in both directions; right face free

## Material
- Conductivity k = 80 W/m·K
- Young’s modulus E = 180 GPa
- Poisson’s ratio ν = 0.3
- Thermal expansion α = 12×10⁻⁶ /K
- Reference temperature 300 K

## Results

### Temperature
The temperature field is essentially one-dimensional through the thickness and is identical for both stress calculations.

![Temperature field](Temperature.png)

### Simple constrained thermal stress
Fully constrained estimate σ = E α ΔT / (1-ν). This is an upper-bound screening value.

![Constrained thermal stress](Thermal_Stress.png)

### von Mises stress
Result of the linear-elastic FEM solve with thermal expansion and the stated supports.

![von Mises stress](von_Mises_Stress.png)

## Notes
Side-by-side comparison shows that the peak von Mises stress is lower than the simple fully-constrained thermal-stress value, 
but the reduction is modest.  With u_x=0 enforced on both ends, the tile cannot elongate as a rigid body. The remaining stress relief 
comes only from the free top face and from Poisson effects. Consequently the von Mises stress stays relatively high and is distributed through 
the thickness rather than being concentrated at a single support. The simple constrained formula σ = E α ΔT / (1-ν) remains a 
conservative upper bound; the FEM result is the more accurate value once these support conditions are applied.
