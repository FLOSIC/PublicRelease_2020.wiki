The **NRLMOL_INPUT.DAT** is an auxiliary input file that allows setting of calculation parameters. If it does not exist, then it will be created by the FLOSIC executable using default values.

The NRLMOL_INPUT.DAT with default parameters as of today (August 15, 2019) is given below.

<pre>
# Put Y,N or number next to the equal sign to determine execution  
# Don't forget the quotation marks for the letters  
# All variables in this list end with V  

&input_data  
ATOMSPHV      = 'N'  
BASISV        = 'DEFAULT' ! Specify basis for calculation(basis.txt)  
CALCTYPEV     = 'LBFGS'  
DFTD3V        = 'N' ! Set to Y to do include Grimmes DFT-D3 dispersion  
DIAG1V        =  1  ! diagonalization to use on regular arrays (diagge.f90)  
DIAG2V        =  1  ! diagonalization to use on packed arrays (diag_dspgv.f90)  
DIAG3V        =  1  ! diagonalization to use on parallel (sdiagge_n.f90)  
DMATV         = 'N' ! Create/use/mix density matrix  
DOSOCCUV      = 'N' ! Controls whether to calculate density of states (only in DFA)  
FIXMV         = 'N' ! Fix spin moment  
JNTDOSV       = 'N' ! This calculates joint density of states (only in DFA)  
MAXSCFV       = 100 ! Maximum SCF iterations  
MIXINGV       = 'P' ! (H)amiltonial (P)otential (D)ensity matrix mixing  
NONSCFV       = 'N' ! Set to Y to do a non SCF calculation  
NONSCFFORCESV = 'N' ! Set to Y to calculate forces in a non SCF calculation  
NWFOUTV       = 10 ! Write WFOUT file for every N-th iteration  
POPULATIONV   = 'N' ! Population analysis  
RHOGRIDV      = 'N' ! Set to Y to execute RHOGRID  
SCALEDLBFGSV  = 'Y' ! Set to Y to scaled LBFGS (only in SIC)  
SCFTOLV       = 1.0D-6 ! SCF tolerance  
SPNPOLV       = 'N' ! Run spin polarized calculation from CLUSTER  
VERYFINEMESHV = 'N' ! Set to Y to use very fine mesh  
SYMMETRYV     = 'N' ! Set to Y to detect symmetry 
WFGRIDV       = 'N' ! set to Y to write orbitals in cube format (only in DFA)  
WFFRMV        = 'N' ! set to Y to write Fermi orbitals in cube format (only in SIC)  
&end
</pre>

A large number of entries related to calculation of certain properties are given as yes or no. Here **N** means _NO_. If **Y** then the calculation of a given property is requested. Note that certain calculations such as the calculation of joint density of states is often useful only at the final converged geometry.

Most of the variables are explained briefly in the NRLMOL_INPUT.DAT file. Below we add some comments on a few of them.

1. ATOMSPHV: Set to **Y** to calculate charge and spin charge in each inequivalent atom integrated over a sphere of specified radius.
2. BASISV: Default value is **DEFAULT** which refers to the NRLMOL basis optimized for the PBE functional. This variable specifies which basis set is to be used. Users interested in using standard sets from the literature should look up basis.txt in the basis subdirectoy, located in the source directory of the code. This file lists all the basis sets available. The user needs to specify only the first string before the ”.” from the entries in basis.txt. For example, if the user wants to use 6-31G basis then DEFAULT should be replaced with 6-31G.
3. CALCTYPEV: Default is **LBFGS**. Alternate choices: **SCF-ONLY**, **CONJUGATE-GRADIENT**.  
* LBFGS : Atomic geometry optimization is done using the LBFGS algorithm.
* SCF-ONLY : This choice is used when the user is not interested in an atomic geometry optimization. Atomic forces are not computed with this setting.
* CONJUGATE-GRADIENT : Atomic geometry optimization is done using the conjugate-gradient algo- rithm.
4. DIAG1V = Default is **1**. This variable allows different diagonalization algorithms to be used for diagonalization of the Hamiltonian. The options for this variable are:  
0: DSGVX (LAPACKL: computes selected eigenvalues, and optionally eigenvectors).  
1: DSGVD (Default if matrix size is below 100). Uses a divide and conquer  algorithm to compute eigenvectors.  
2: DSGV (This is the slowest of the available) option.
5. DIAG2V = Default is **1**. This variable allows diagonalization of the Hamiltonian using packed storage format for memory savings. This is useful for large system sizes. Available options are:  
0: DSPGVX (LAPACK: computes selected eigenvalues, and optionally eigenvectors).  
1: DSPGVD (Default if matrix size is below 100). Uses a divide and conquer algorithm to compute eigenvectors.  
2: DSPGV (QR- factorization. This is the slowest of the available) option.  
The option 1 (DSPGVD) is the fastest if all eigenvectors are required otherwise use the default 0. Note that FLOSIC doesn’t use **SCALAPACK**
6. POPULATIONV = Default is **N**. When it is set to Y, Mulliken and Lowdin Population analysis calculations are run. Note that this is available only for spin-polarized calculations.
7. RHOGRIDV = Default is **N**. When set to Y, a CUBE file for visualization of total and spin density (spin up - spin down) is generated.
8. SCALEDLBFGSV = Default is **Y**. This indicates the FOD optimization algorithm. Here scaled LBFGS is set as the default FOD optimization routine. Conjugate Gradient is used when this option is set to ‘N’.