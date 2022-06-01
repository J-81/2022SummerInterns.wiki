These should be preinstalled on your machine.
If they are not, reach out to your intern mentor.

### All Operating Systems

- [Anaconda](https://www.anaconda.com/products/distribution)
  - How will we use this?
    - Anaconda (often colloquially referred to as conda) will be used to access bioinformatics libraries and tools.
  - How to install?
    - Install via OS specific installer obtained from this [page](https://www.anaconda.com/products/distribution).

- [VSCode](https://code.visualstudio.com/)
  - How will we use this?
    - This integrate development environment (IDE for short) includes a powerful editor, version control, automatic code formatting and other features that enhance the programming experience within a GUI.
  - How to install?
    - Install via OS specific installer obtained from the VSCode downloads [page](https://code.visualstudio.com/download).

### Windows Only

- [MobaXterm](https://mobaxterm.mobatek.net)
  - How will we use this?
    - This provides a better command line experience especially useful for interacting with remote systems.
  - How to install?
    - Install using the 'Installer Edition' .msi file found [here](https://mobaxterm.mobatek.net/download-home-edition.html)

## Conda Environment Setup

Conda allows one to install tools in isolated environments.  This is often much simpler that installing tools through other means (assuming of course that tools exist on Anaconda)

### How To Install Internship Conda Environments

The following environments will be needed during the internship.

``` bash
conda env create -f <file.yml>
```

All files are located in the 'condaEnv_yamls' directory contained in this packet.

Below the tools installed in each environment are listed:

- glds_microarrays_nf
  - [python](https://www.python.org/)
  - [r](https://www.r-project.org/)
  - [pandoc](https://pandoc.org/)
  - Key R Libraries
    - [knitr](https://github.com/yihui/knitr)
    - [bioconductor](https://www.bioconductor.org/)
    - [limma](https://bioconductor.org/packages/release/bioc/html/limma.html)
    - [oligo](https://bioconductor.org/packages/release/bioc/html/oligo.html)

- nextflow
  - [nextflow](https://nextflow.io/)