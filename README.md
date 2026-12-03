# Continuous-Wave and Passively Q-Switched Operation of a Diode-Pumped Nd:YAG Laser

## Abstract

This repository contains the data and analysis scripts for our study of a diode-pumped Nd:YAG laser in a hemispherical resonator, run first in continuous-wave mode and then passively Q-switched with a Cr(4+):YAG saturable absorber. The scripts calibrate the pump diode power against injection current and fit the Nd:YAG output power against pump power (threshold and slope efficiency) and against diode temperature (position of the output maximum). An image-processing pipeline takes photographs of the transverse modes TEM00–TEM40, extracts and symmetrizes their intensity profiles, and splits each one into Hermite-Gaussian modes with a non-negative least-squares fit. Further scripts measure the Q-switched pulse width (FWHM with propagated uncertainty) from oscilloscope traces, and compare FFT spectra with the predicted pulse repetition rate. Running them reproduces all the figures and fitted values in the paper.

## Data
All experimental data files are provided in the `data` directory. 

## Scripts in order

1. diode_current.ipynb - processes diode power vs current measurements - requires `data.xlsx` in the workdir. Produces figure 2 
2. laser_current.ipynb - processes laser power vs current measurements - requires `data.xlsx` in workdir. Produces figure 3
3. laser_temp.ipynb - processes laser power vs diode temperature measurements - requires `data.xlsx` in workdir. Produces figure 4
4. TEM.ipynb - processes TEM images (results are from NNLS fit attempt) - requires `TEM?0.bmp` images in workdir. Produces figures 5,6,7,8,13,14 and table 1.
5. FWHM.ipynb - processes pulse recordings into FWHM vs current graph - requires `PULSE?.csv` files in workdir. Produces figures 9,10
6. frequencies.ipynb - processes FFT recordings and compares to theory - requires `FFT?.csv` files in workdir. Produces figures 11,12

These scripts are intended to run in a Google Colab environment, though can be run in jupyter notebook with the proper libraries installed. 