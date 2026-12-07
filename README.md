# Matrix Effects and Interferences in LC–HRMS Metabolomics of Plasma

This repository contains the R code for data extraction, data wrangling and figure generation. It reproduces the analyses and figures (main and supplementary) of the article cited below.

## Data

The raw files (.raw) and derived files (.mzML) are in MetaboLights study [MTBLS13682](https://www.ebi.ac.uk/metabolights/MTBLS13682). The processed data used by the code are in the `Data` folder of this repository.

## How to run

1. Download study MTBLS13682 from MetaboLights. The whole study is fine; the code only uses the mzML files (in `FILES/DERIVED_FILES`).
2. Open `Matrix-Effects-and-Interferences.Rproj` in RStudio.
3. Install the package versions used for the article (once):
   ```r
   install.packages("renv")
   renv::restore()
   ```
4. Open `PCI-ME Code.Rmd` and, in the section **Before you start** at the top, paste the path of the downloaded MTBLS13682 folder:
   ```r
   mzml_data_dir <- "C:/Users/yourname/Downloads/MTBLS13682"
   ```
5. Run the document. The code checks that all mzML files are present, then saves the figures in `Figures/` and the results in `Results/`.

The analysis was developed with R 4.3.3.

## How to cite

If you use this code, please cite:

Malheiro, D. B. A., Johnsen, L. G., Danielsen, M., Nielsen, N. J., & Christensen, J. H. (2027). LC–HRMS metabolomics of plasma samples: Diagnosing interferences, contaminants and matrix effects using post-column infusion of stable isotope-labelled standards. *Journal of Chromatography A*, *1793*, 467672. https://doi.org/10.1016/j.chroma.2026.467672

```bibtex
@article{Malheiro2027PCI,
  title   = {{LC--HRMS} metabolomics of plasma samples: Diagnosing interferences, contaminants and matrix effects using post-column infusion of stable isotope-labelled standards},
  author  = {Malheiro, Daniel B. A. and Johnsen, Lea G. and Danielsen, Morten and Nielsen, Nikoline Juul and Christensen, Jan H.},
  journal = {Journal of Chromatography A},
  volume  = {1793},
  pages   = {467672},
  year    = {2027},
  doi     = {10.1016/j.chroma.2026.467672}
}
```

## License

The code is released under the MIT License (see `LICENSE`).
