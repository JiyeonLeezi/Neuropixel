## Spike sorting: Kilosort4 (gengpu)
module purge  
module load mamba/24.3.0	  
mamba activate kilosort	  
python -m kilosort  

## Auto-curation: Bombcell (Jupyter)
BombcellScript_spikeGLX.ipynb  

## Manual-curation: Phy (gengpu)
module purge  
module load mamba/24.3.0  
source activate phy_env  
export PYTHONNOUSERSITE=1  
cd /projects/p52962/rawData/expt_20260729_rat18/rat18_ap2500_ml4600_dv1000_g0/rat18_ap2500_ml4600_dv1000_g0_imec0/kilosort4  
phy template-gui params.py  

## Analysis (Jupyter)
AnalysisCode.ipynb  

