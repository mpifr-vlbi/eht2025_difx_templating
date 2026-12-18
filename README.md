# eht2025_difx_templating

# Correlation Environment

Use DiFX-2.9.1/2.9.x - tbd

Use CALC 11 rather than the old default CALC 9.1 model by, e.g.,
```
$ calcifMixed --calc=difxcalc *.calc
$ startdifx --dont-calc *.input
```

Channel definitions are sorted in numerically increasing order in the DiFX v2d file to keep CASA data reduction happy.

# Notes from MT

Priority track e25c04 to be correlated first.

# Notes on Stations

The SMT 345G receiver is not sideband reparating; LSB folds onto USB (b2+b3, b1+b4).

The South Pole (SPT) did not get scheduled and did not observe.

# TODO

# Tracks

```
Track  doy  Freq  HOPS  Stations
e25j21 021  230G  tbd   Gl Lm Pv Nn, only b3
e25c04 094  230G  3863  Aa Ax Gl Kt Ky Lm Mg Mm Nn Sw [Pv]
e25a06 095  230G  3864  Aa Ax Gl Kt Ky Lm Mg Mm Nn Pv Sw
e25f08 097  345G  3865  Aa Ax Gl Mg Mm Nn Pv [Sw]
e25e09 098  230G  3866  Aa Ax Gl Kt Ky Lm Mg Mm Nn Pv Sw
```

Stations in brackets were scheduled but did not observe.

## e25c04

NOEMA ref ant A10 Polyfix unit 4 was running on a wrong firmware version during the entire track e25c04, 180deg phase jumps every 64 MHz.

## e25f08

NOEMA phased with reference pad E003. From 097-2306 to 098-043 suffered from site power cuts. Remainder of track with 1 antenna only, still pad E003.
