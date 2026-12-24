# hybrid-rocket-motor-design
Preliminary design and nozzle CFD of a 1000 N·s hybrid rocket motor (paraffin fuel)
# Hybrid Rocket Motor Design (1000 N·s, paraffin fuel)

Preliminary design of a small hybrid rocket motor, by Maamir Ryad
and Khaled Merini (M2 Énergétique, USTHB).

## Contents
- `hybrid_motor_calculations.pdf`: N2O/paraffin design, from tank to nozzle
- `CFD_validation_nozzle.pdf`: nozzle CFD for an O2/paraffin configuration

Note: these are two different configurations. The CFD study does not
validate the N2O design.

## Methods
NASA CEA (RocketCEA), CoolProp, Python transient simulation,
Ansys Fluent (2D axisymmetric, conjugate heat transfer)

## Key results
- N2O design (simulation): 1002 N·s in 3.95 s, average thrust 254 N,
  average chamber pressure 20.2 bar
- O2 nozzle (CFD): exit Mach 2.395; mass flow within 4.5 % of the
  1D value

## Limitations
Numerical study only. No firing test. Regression law and injector
discharge coefficient are assumed, not measured. Not a build guide.

## Contributions
- Motor design: Maamir Ryad, Khaled Merini
- Report writing: Maamir Ryad

