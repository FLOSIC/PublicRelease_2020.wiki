Basic input files for FLOSIC are called “CLUSTER” and “FRMORB”. The files require minimal input from the user and most parameters required for the calculations are set with default values. You can specify some parameters that control the calculations in the file called “NRLMOL_INPUT.DAT”. A version of this file with default values is created in the run directory if it does not exist. We will discuss the details of the parameters in the “NRLMOL_INPUT.DAT” in a later section.

For now let’s work on setting up the “CLUSTER” file. It is the minimal input needed to run the FLOSIC code.

An example CLUSTER file is shown below for the LiH molecule. The format is described in more detail in tutorial 1.

`GGA-PBE*GGA-PBE          (DF TYPE EXCHANGE*CORRELATION)`  
`NONE                     (TD, OH, IH, X, Y, XY, ... OR GRP)`  
`2                        (NUMBER OF INEQUIV. ATOMS)`  
`0.0000  0.0000  0.0000 3 ALL`  
`0.0000  0.0000  3.0139 1 ALL`  
`0.0 0.0                  (NET CHARGE AND NET SPIN)`  
` --------------OR-------------------`  
`@XMOL.DAT`  
` IF YOU WISH TO START FROM AN XYZ XMOL FILE`

FLOSIC requires Fermi orbital descriptors (FODs) to create Fermi orbitals. These can loosely be thought of as classical electron positions, such that, in general, when there is a bond between atoms, there are FODs positioned at or near the bond center, and when there are lone pairs, there are FODs positioned near the atom but away from the bond directions. To create starting FOD positions, you can either place them by hand or use a FOD generator such as the fodMC code (None of the FOD generators are black boxes, so the positions that are created from them should be inspected prior to use in a FLOSIC calculation). You can obtain a copy of the fodMC and documentation here.

To run a FLOSIC calculation, a FRMORB file is required, which contains positions for FODs. An example FRMORB file is shown below for the LiH molecule defined in the CLUSTER file above.

`22`  
`0.000 0.000 0.000 0.000`  
`0.000 2.500 0.000 0.000`  
`0.000 0.000 0.000 2.500`  


The first line states how many spin-up and spin-down FODs are used in the calculation. There are 2 spin-up FODs, so the next 2 lines (lines 2-3) contain x, y, z coordinates for spin-up FODs. There are also 2 spin-down FODs, so the last 2 coordinates are for spin-down FODs (lines 4-5).

Before starting a FLOSIC calculation, make sure that the CALCTYPEV option in the NRLMOL_INPUT.DAT file is set to ‘SCF-ONLY’ instead of ‘LBFGS’. This ensures that atomic geometries will not be updated after each self- consistent energy evaluation. This is standard practice when FOD positions are being optimized.

Try running the code using the example CLUSTER and FRMORB files given above. The final energy (EDFT+SIC) in the SUMMARY file after a completed self-consistent calculation should be **-8.052832** Hartree.

You’ll notice that the FOD positions in FRMORB have been moved, as they are being optimized, similar to an atomic geometry optimization at the DFT level. Previous FOD geometries are contained in the “records” file, along with FOD forces.