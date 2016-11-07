* **Step one: Generate IBZKPT**

    - This does not need to finish,  we just need to generate IBZKPT (Unlike DFT calculations, a Hartee-Fock calculation can NOT be continued from an existing CHGCAR file since the non-local exchange is not determined by the charge density but by the density matrix and/or the KS-orbitals). [Example input files found here](https://github.com/lucydot/wiki/blob/master/bs_hybrid_SoC/input_one.tgz).

    - INCAR settings:
        - `ISYM = 0` as spin-oribt coupling can lower the symmetry
        - `NSW = 0` as it is a static calculation
    
    - Submission:
        - Use the vasp_ncl binary

* **Step two: Band structure calculation**

    - [Example input files found here](https://github.com/lucydot/wiki/blob/master/bs_hybrid_SoC/input_two.tgz).

    - IBZKPT from self consistent run becomes KPOINTS for this run.
    - INCAR settings as above plus:
        - `NELMIN = 5` (VASP terminates when total energy is converged. Our new KPOINTS have zero weighting so do not contribute to total energy - so we must force VASP to do minimum number of steps)
    - KPAR:
        - As this is a computationally demanding calculation, we do not want to overkill on the density of k-points along high symmetry lines. I have found that 0.02 angstrom spacing gives accurate results but this is system dependant. 
        - To generate k-points at a set spacing I use my [spacetools.py] (https://github.com/lucydot/scripts/blob/master/bitsbobs/spacetools.py) script which gives the number of k-points in the first leg of the kroute and the length of each BZ-vector in k-space.
        - I then input this into Keith's kroute fortran script to generate the route. 
        - There are other scripts for calculating k-routes also available [here] (https://github.com/keeeto/kpoints-brillouin/blob/master/kpoints-bz-vasp.py). 
        - New k-route is amended to the IBZKPT of the previous run. Make sure to delete any lines which shouldn't be read by vasp. The number of k-points at the top of the file must be changed.: 

            `spacetools --space real --vectors 0.5,0.5,0.0 0.5,0.0,-0.5 0.0,0.5,-0.5 -m 5.6536 -d 0.02 -p 0.5 0.0 0.5`

    - Parallelisation: 
        - I manually set NPAR,KPAR and NBANDS. NBANDS should be set according to the number of bands used by vasp in the first step. You may want to round up or down a little so that there are no cores sitting idle. This will depend upon NPAR, KPAR and cores/node.
        - For hybrid calculations NPAR=no.of core, no other option available...
        - ....But we can use KPAR. 
        - Example one: Set no. of bands in GaAs to 24 , NBANDS = 24 and run on 1 node (1x24cores) with KPAR=1 (NPAR=24). 
        - Example two: Set KPAR=4 (NPAR=24) with NBANDS=24 and run on 4 nodes (4x24 cores). This should speed up nicely as outlined in last reference (for 500 k-points, GaAs took 3 hours on Archer with this setup).
        - Advice taken from Peter Larsson's blog: https://www.nsc.liu.se/~pla/

    - Submission as above plus:
        - Request bigmem nodes (128GB RAM) on Archer with 
        `-l select=[nodes]:bigmem=true` 

* **Step three: Post-processing**

    - Use Jonathan's scripts for generating bandstructures. 
        - Run script [BandEnergies.py](https://github.com/lucydot/scripts/blob/master/vaspscripts/BandEnergies.py) to generate two output files
        - Amend the script [BandStructure.py](https://github.com/lucydot/scripts/blob/master/vaspscripts/BandStructure.py):
            - change output filename and title on graph
            - change high symmetry points
            - change the (reciprocal) lattice vectors. You can get these using spacetools.py. Example:
            
            `spacetools --space real --vectors 0.5,0.5,0.0 0.5,0.0,-0.5 0.0,0.5,-0.5 -m 5.6536 `
        - Run the script 'bandstructure'

    - [Output bandstructure found here] (https://github.com/lucydot/wiki/blob/master/bs_hybrid_SoC/bs_CdTe_hybrid_SoC.png).

nb: I'd like to try taking a pre-converged WAVECAR from non-hybrid bandstructure and then use this as starting calculation in hybrid bandstructure but unfortunately it gives errors on the first electronic loop for me: "PZSTEIN parameter number 4 had an illegal value"

Sources:

http://tss-issues.group.shef.ac.uk/wiki/doku.php?id=hse_vasp_band_structure
http://cms.mpi.univie.ac.at/vasp/vasp/Accurate_DOS_Band_structure_calculations.html
https://www.nsc.liu.se/~pla/blog/2012/11/26/vaspkpar2/