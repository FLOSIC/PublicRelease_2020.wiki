This tutorial explains how to do a FODs optimization taking the example of the water molecule. It is recommended to run a DFT calculation first to get the DFT optimized density. To do this, we start from the usual CLUSTER file:

<pre>
GGA-pbe*GGA-PBE      (DT TYPE EXCHANGE*CORRELATION)
NONE                 (TD, OH, IH, X, Y, XY, ... OR GRP)
3                    (NUMBER OF ATOMS)
  0.000   0.000   0.0   8  ALL  (R, X, ALL-ELECTRON)
  1.443   1.128   0.0   1  ALL  (R, X, ALL-ELECTRON)
 -1.443   1.128   0.0   1  ALL  (R, X, ALL-ELECTRON)
 0.000   0.000                  (NET CHARGE AND NET SPIN)
</pre>

In the NRLMOL_INPUT.DAT file we change CALCTYPEV from ‘LBFGS’ to ‘SCF-ONLY’ to switch off the molec- ular optimization. We also turn on the unrestricted calculation setting SPNPOLV = ‘Y’. Then we run FLOSIC in a new directory with only CLUSTER and NRLMOL_INPUT.DAT files:

$ **PATH_TO_FLOSIC/nrlmol_exe > print.DFT**

All the normal outputs for a DFT calculation are generated. If the calculation finished correctly, we should have the
following RUNS file.

<pre>
    0     1             ITBEG, NCALC
    4     4             START: 0-SCR.NUC, 1=HAM, 2=POT, 3=LSF, 4=WFUNC, 5=WFUNC_FRAG
    0                   START HAMILTONIAN IS INTERPOLATED: 0=NO, 1=YES
</pre>

The second number in the first line may be different if a molecular optimization was carried out. It is important to check that we have 4 4 in the second line. This tells FLOSIC to use the wave function stored in WFOUT to start the next calculation.

Now, we have to include the FOD positions. Here, we can use the Monte-Carlo FOD generator fodMC. It should be noted that the fodMC is not a blackbox method, and FOD positions resulting from the code should be verified by the user before use in a FLOSIC calculation. For this example, we copy XMOL.xyz into a file named system and edit the second and last lines as shown: