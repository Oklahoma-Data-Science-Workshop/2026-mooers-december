# Protein Crystallography on OSCER

**Abstract:** Protein crystallography is essentially impossible without computers because it requires fast Fourier transforms of diffraction data to obtain electron density maps.
I will review the crystallographic computing software stack. Most routine tasks can be run locally, with or without AI. 
We have moved most of this crystallographic software stack to OSCER to tackle non-routine tasks and datasets. 
I will review scenarios where OSCER is useful, including the processing of multiple-pass X-ray diffraction image datasets. 
I will present autoxds, which runs XDS and this pointless, aimless, and truncate from CCP4 with a single command. 
Autoxds enables SLURM job arrays to test alternative data-processing parameters, including the resolution limit. 
SLURM job arrays generalize to other fields where parameters are varied to obtain optimal results.


# Slide

The corrected slides are posted in the PDF file.



# Related Links

- [autoxds-slurm](https://github.com/MooersLab/autoxds-slurm)
- [bandicoot-ai](https://github.com/MooersLab/bandicoot-ai)
- [bandicoot-el](https://github.com/MooersLab/bandicoot-el)
- [autoxds for the Mac](https://github.com/MooersLab/autoxds4mac)
- [Aimless Summary Table](https://github.com/MooersLab/aimless-summary-table-extraction)
- [Wilson Plot](https://github.com/MooersLab/wilson-plots)
