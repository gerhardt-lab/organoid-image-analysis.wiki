# Workflows for vascularized organoid image analysis


## Installation

### Conda

Create a python environment. We recommend using conda, but others will work as well. For conda please create and environment with

conda create -n "organoid-env" python=3.11

pip install -r requirements.txt

(or conda install --yes --file requirements.txt)

### uv

The project is setup for uv and you can simply run it.

## Run 

You can run the pipeline with

python main.py /path/to/parameters.yml --input_folder /path/to/input_folder/ --key_file /path/to/key_file.csv --output_folder /path/to/output/

How the data and key file needs to be organized will be discussed in the next section.

## Data preparation 

### Parameter file

A yaml file needs to be prepared with specifications on image data and parameters.

### Catalogue



### Device setup

A mask device geometry can be provided automatically using the SAM model or manually using Fiji. In case the automatic segmentation does not work, e.g. due to the specific microscope setup and/or staining protocol. To create a mask manually, use Fiji, create a blank tiff with the same pixel resolution and pixel/micron ratio (Analyze -> Set Scale) and then synchronise the windows (Analyze -> Tools -> Synchronise Windows) with the original image file. The device mask can then be manually annotated using the Brush and Bucket Fill tools to align the image data with the device geometry for comparative analysis.



