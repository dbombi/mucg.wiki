Welcome to the MUCG wiki!

MUCG is based on MAP_STEEL_MUCG83 and MAP_STEEL_MUCG46B and is a very powerful program for the modelling of transformations in steels. It can be used to calculate a TTT diagram, however an enormous amount of phase diagram and kinetic and thermodynamic information is generated. The program is essential for any of the solid state phase transformations from austenite to martensite, bainite, Widmanstätten ferrite, allotriomorphic ferrite, etc. and  includes the effect of austenite grain size, stress and plastic strain in the austenite prior to its transformation.

The TTT diagram consists of two C-curves for the initiation of transformation, where the higher temperature C-Curve is for reconstructive ("diffusional") reactions such as allotriomorphic ferrite and bainite. The lower C-curve is for displacive reactions such as Widmanstätten ferrite, bainite and acicular ferrite

* `FPRO` is the driving force for allotriomorphic ferrite formation by a paraequilibrium mechanism. All driving forces are in units of J/mol and all calculations are for the paraequilibrium state.
* `GMAX` is the driving force for nucleation.
* `TEMP` and `CTEMP` are temperatures in kelvin and centigrade, respectively.
* `XNUCLEUS` is the optimum nucleus carbon concentration in mole fraction.
* `XEQ` is the paraequilibrium carbon concentration of austenite in mole fraction.
* `XEQ2` is the same as XEQ but allowing for 50 J/mol of strain energy in the ferrite in order to do calculations for Widmanstatten ferrite.
* `FTO` is the driving force for diffusionless transformation [2, Fig. 6.2c].
* `XTO` is the T-zero carbon concentration in mole fraction [2, Fig. 1.4].
* `XTO400` is the same as XTO, but with 400 J/mol of stored energy in the ferrite, to allow calculations on bainite.
* `SHEART` and `DIFFT` and  are the times in seconds of the lower and upper C-curves of the TTT diagram and are also written in `ttt.txt` file.

Input for program is compositions (in wt %) of eleven constituents, where maximum and minimum limits imposed on each constituent are shown during input. Grain size is entered in micrometers with default grain size 40 micrometers. Tensile or compressive pre-stress and pre-strain are entered in MPa and mm/mm, respectively.

