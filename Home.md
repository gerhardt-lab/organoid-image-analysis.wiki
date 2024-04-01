# Workflows for vascularized organoid image analysis!


## Installation

Create a python environment. We recommend using conda, but others will work as well. For conda please create and environment with

conda create -n "organoid-env" python=3.11

conda install --yes --file requirements.txt

## Device setup

A mask device geometry can be provided automatically using the SAM model or manually using Fiji. In case the automatic segmentation does not work, e.g. due to the specific microscope setup and/or staining protocol. To create a mask manually, use Fiji, create a blank tiff with the same pixel resolution and pixel/micron ratio (Analyze -> Set Scale) and then synchronise the windows (Analyze -> Tools -> Synchronise Windows) with the original image file. The device mask can then be manually annotated using the Brush and Bucket Fill tools to align the image data with the device geometry for comparative analysis.

