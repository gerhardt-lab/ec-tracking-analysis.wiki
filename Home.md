# Endothelial cell tracking - documentation


The installation is straight forward. It is recommended to create a python environment using conda, virtualenv or similar. Using conda you can install all packages needed via

conda create -y -n ec-tracking-analysis python=3.8

conda activate ec-tracking-analysis

pip install -r requirements.txt

The requirements.txt is in the root of the repository.


## Data preparation



To run the analysis pipeline just type

python run.py parameters.yml