# hpt-blade-catia-abaqus
# HPT stage 1 blade and disk: parametric CATIA V5 model and ABAQUS set-up

A model of the stage 1 high-pressure turbine (HPT) rotor of a CFM56-5B class turbofan. CATScript macros build the disk, blade, seals, bolts and the full rotor assembly in CATIA V5. A parametric version of the blade can be resized from an Excel design table, and a one-blade sector is exported for static analysis in ABAQUS.

The geometry is an approximate reconstruction from a traced meridional section and public data, mainly the EASA type-certificate data sheet E.003. Airfoil shapes, blade count, fir-tree dimensions and bolt and hole counts are my own design choices. Nothing in this repository is OEM data.

<!-- Add a render of the rotor here, for example: ![HPT stage 1 rotor](docs/images/rotor.png) -->

## Parts

| Part | Script | Description |
|---|---|---|
| Disk | `HPT_DISK.CATScript` | Revolved profile, 80 two-lobe fir-tree slots, 30 bolt holes on the front flange |
| Blade | `HPT_BLADE.CATScript` | Fir-tree root, 6 mm shank, platform and a lofted airfoil |
| Forward shaft and seal | `HPT_FWD_SHAFT_SEAL.CATScript` | Front shaft, five knife-edge seal and front blade retainer in one part |
| Aft retainer | `HPT_AFT_RETAINER.CATScript` | Seal plate with two knife edges |
| Bolt set | `HPT_BOLT_SET.CATScript` | Through bolt, washers and flange nut |
| Stage 1 rotor | `HPT_STAGE1_ASSEMBLY.CATScript` | 113 components: disk, 80 blades, 30 bolt sets, seal and retainer |
| ABAQUS sector | `HPT_ABAQUS_SECTOR.CATScript` | 1/80 disk sector (±2.25°) with one blade, written to STEP AP242 |

## Parametric blade

The parametric blade (`HPT_BLADE_PARAM.CATPart`) is driven by 29 parameters:

* chord, thickness and camber scale, stagger, lean and sweep at the hub, mid span and tip
* blade count, platform clocking angle and gap
* root axial length and shank thickness
* four fillet groups
* squealer tip depth and rim thickness

Values at the three span stations are joined by a quadratic law along the span. The design table `HPT_BLADE_Parameters.xlsx` holds 10 configurations, with the baseline in row 1.

The model reports its volume, mass, centre of gravity, the throat opening at three sections and the hub clearances to the platform slash faces. CATIA does not re-evaluate measure formulas on `Part.Update`, so run `Refresh_Outputs.CATScript` after changing a parameter. Deactivate the design table before driving the parameters from a script, ANSYS or Isight.

## Fir-tree fit

With the blade in its running position:

| Faces | Gap (mm) |
|---|---|
| Upper load flanks | 0.000 |
| Lower load flanks | 0.025 |
| Non-contact flanks and neck walls | 0.150 |
| Slot bottom (cooling plenum) | 5.16 |

The upper lands therefore carry load first. Load flanks are at 40° to the tangential direction and the lobe depth is 2.1 mm.

## ABAQUS model

Units are mm, N, t, s, MPa and °C. The frame is the engine frame: X along the engine axis (aft positive), Y radial and Z tangential.

Current state:

* Four parts (root, platform, airfoil and tip) joined by tie constraints, about 578,000 C3D20R and C3D10 elements, with no element failing the analysis checks.
* Static load cases for centrifugal load, temperature and gas pressure.
* Speed: 100% N2 = 14,460 rpm (ω = 1514.25 rad/s), taken from the EASA data sheet, where 15,183 rpm is 105%.
* Material: single-crystal nickel superalloy (René N5 data from published sources), density 8.636e-9 t/mm³.

Next steps:

* Single-crystal orientation with the [001] direction along the blade radius
* Two-step analysis with geometric nonlinearity: centrifugal load with an imported temperature field, then gas pressure
* Surface-to-surface contact on the fir-tree flanks (friction coefficient 0.3)
* Cyclic symmetry with 80 sectors
* Gas pressure mapped from a CFD point cloud, since uniform pressures on each side of the airfoil gave a tangential force several times too high

## Running the scripts

The scripts were run in CATIA V5-6R2022 (R32). Run each `.CATScript` from Tools > Macro > Macros in this order: disk, blade, forward shaft and seal, aft retainer, bolt set, assembly, ABAQUS sector.

## Limitations

* The geometry is approximate and is not OEM data.
* The airfoil is solid. Cooling holes are blind features and there are no internal cooling passages.
* Blade metal temperatures and the airfoil pressure distribution are not published, so the thermal and pressure loads are assumptions.

## References

* EASA Type-Certificate Data Sheet E.003, CFM International CFM56 series engines
* R. H. Aungier, *Turbine Aerodynamics*, ASME Press, 2006
* L. J. Pritchard, An eleven parameter axial turbine airfoil geometry model, ASME 85-GT-219, 1985

# ABAQUS scratch and result files
*.lck
*.rec
*.sim
*.prt
*.msg
*.dat
*.sta
*.res
*.mdl
*.stt
*.023
*.ipm
*.log
*.abq
*.pac
*.sel
*.odb
*.odb_f
abaqus.rpy*
abaqus_acis.log

# CATIA cache and backup copies
*.cgr
*_before_*.CATPart

# Office lock files
~$*

# Python
__pycache__/
*.pyc

# OS files
Thumbs.db
desktop.ini
.DS_Store
