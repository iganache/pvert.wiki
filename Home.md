# pvert
pvert is a set of Python and MATLAB codes for modeling radar backscatter and emission from one and two layer geologic media, with or without distributed heterogeneities. Backscattering and emission from homogenous media with rough interfaces are computed using the Improved Integral Equation Method (Fung et al., 2002). EM wave propagation and scattering within a homogenous background medium with discrete, spheroidal scatterers are described using vector radiative transfer (VRT) relations.

## Usage


### Step 1: Create conda environment using the yml file and activate the environemnt
`conda env create --name py36-vrt --file=py36-vrt.yml`

`conda activate py36-vrt`


### Step 2: Setting up matlab engine for python
MatLab needs to be installed and licensed to run the I2EM surface scattering model. Python files for calculating rough surface scattering are included for user without MatLab access, but please note that the python I2EM filed do not currently compute cross-polarized backscatter.

Activate the newly created conda environment if not already activated.
Execute the following set of commands within the new conda environemnt.

`cd <matlabroot>/extern/engines/python`

`sudo mkdir build`

`sudo chmod 777 build`

`python setup.py install`


### Step 3: Modify input and output variables in run_vrt.py