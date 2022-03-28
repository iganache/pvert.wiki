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
Open and edit the run_vrt file to set 

- input parameter values in the input dictionary

- types of scattering mechanism to model 

- output csv file path


**Example 1 - surface scattering**


```
dict_list = generate_dictlist(thetai=list(np.linspace(0.0, 80.0, 10)),
                                   d=[0.126], 
                                   atm_eps = [1+0j], 
                                   eps2r=[9], eps2i=[0.1],
                                   eps1r=[5, 7], eps1i=[.01],
                                   epsincr=[6], epsinci=[.05],
                                   s1=[0.026, 0.04], s2=[0.008],
                                   cl1 = [0.5], cl2 = [0.5],
                                   psdfunc = ["exponential"],
                                   n0 = [1], volfrac = [0.1], 
                                   Dmax = [0.03], Lambda = [500], mu = [100],
                                   a=[None], abyc= [1.0], 
                                   alpha=[0.], beta=[0.])

scattertypes = [["surface"]]
outfile = "Results/surface/case1.csv"
```