### Install picrust2
Create picrust2 conda environment
```bash
conda create -n picrust2
```
Activate the picrust2 environment and install picrust2
```bash
conda activate picrust2
conda install -c bioconda -c conda-forge picrust2=2.3.0_b
```
Test the program
```bash
picrust2_pipeline.py -h
```
Should see manual page with no errors. 

### Run picrust2
First activate the picrust2 conda environment. Then follow the [picrust2 instructions](https://github.com/picrust/picrust2/wiki/PICRUSt2-Tutorial-(v2.3.0-beta))
