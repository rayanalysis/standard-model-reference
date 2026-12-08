# Standard Model Reference (and utilities)

A lightweight Python script providing fundamental physical constants and a Particle dataclass for the Standard Model, with built-in unit conversion utilities for rest mass and energy.

## Features
- CODATA-based fundamental constants (hbar, c, alpha, etc.)
- Immutable Particle class with SI and eV/MeV/amu conversion methods
- Ready-to-use dictionary of Standard Model particles
- Zero external dependencies (Python 3.8+)

## Covered Particles
Quarks: up, down, charm, strange, top, bottom; Charged Leptons: electron, muon, tau; Neutrinos: neutrino_e, neutrino_mu, neutrino_tau; Gauge Bosons: photon, gluon, w_plus, w_minus, z0, higgs; Hypothetical: graviton

## Dependencies
- Python 3.8+ (standard library only: math, dataclasses, typing)
