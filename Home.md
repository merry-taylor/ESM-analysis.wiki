Welcome to the ESM-analysis wiki!
This code performs SNR and percent ripple analysis for bSSFP images.  The formulation for this analysis is laid out in http://onlinelibrary.wiley.com/doi/10.1002/mrm.20052/full.  This analysis compares CS, and SOS to elliptical methods in http://onlinelibrary.wiley.com/doi/10.1002/mrm.25098/full and http://onlinelibrary.wiley.com/doi/10.1002/mrm.26150/full linearized GS, GS, AS, and GAS in simulation.  

Running the code:
Running EllipticalNoiseAnalysis_PaperTissues_Hoff_methods.m will give you a .mat file with the calculated SNR and percent ripple for GAS, GS, and AS for fat, gray matter, and cartilage.
Running EllipticalNoiseAnalysis_AbstractTissues.m will give you a .mat file with the calculated SNR and percent ripple for CS, SOS, and LGS (often referred to as ESM in the code) for the same tissues.

If you want the resulting images from each combination method:
SOS:
CS:
LGS:
GS:
AS:
GAS: