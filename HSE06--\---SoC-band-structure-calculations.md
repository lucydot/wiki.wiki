* Step one: Self-consistent run 

    - This does not need to finish,  we just need to generate IBZKPT (Unlike DFT calculations, a Hartee-Fock calculation can NOT be continued from an existing CHGCAR file since the non-local exchange is not determined by the charge density but by the density matrix and/or the KS-orbitals).
    - Make sure you run with vasp_ncl when using spin-orbit coupling
    - Request bigmem nodes (128GB RAM) with 

        - `-l select=[nodes]:bigmem=true` 

    - INCAR settings:
        - `ISYM = 0` as spin-oribt coupling can lower the symmetry

* Step two: Non-self-consistent run

    - IBZKPT from self consistent run becomes KPOINTS for this run.
    - Make sure you run with vasp_ncl when using spin-orbit coupling
    - INCAR settings as above plus:
        - `ICHARGE = 11` (Non self consistent calculation)
        - `NELMIN = 5` (VASP terminates when total energy is converged. Our new KPOINTS have zero weighting so do not contribute to total energy - so we must force VASP to do minimum number of steps)
        - `IBRION = 1` (Pulay might blow up)

An alternative would be to do the steps above without hybrid (using GGA=PE) to generate a WAVECAR. This is then used as starting point for step 2.

*  Step three: Post-processing

    - Using the scripts from Jonathan to produce band structures, band gaps
    - Using effective mass scripts
 

Is it better to get WAVECAR from none-hybrid bandstructure and then use this as starting calculation in hybrid bandstructure?

Sources:
http://tss-issues.group.shef.ac.uk/wiki/doku.php?id=hse_vasp_band_structure