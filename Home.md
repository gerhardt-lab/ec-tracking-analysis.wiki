# Endothelial cell tracking - documentation


The installation is straight forward. It is recommended to create a python environment using conda, virtualenv or similar. Using conda you can install all packages needed via

conda create -y -n ec-tracking-analysis python=3.8 \
conda activate ec-tracking-analysis \
pip install -r requirements.txt

The requirements.txt is in the root of the repository.


## Data preparation

- key file
- parameters file

## Run analysis

To run the analysis pipeline just type

python run.py parameters.yml

### 1. Step: Preparation of the TrackMate data

- time correction
- add condition information and grouping

### 2. Step: Quality control

- track length -> plots

### 3. Step: Plot trajectories



