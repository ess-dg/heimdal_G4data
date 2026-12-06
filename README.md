# heimdal_G4data

Repository for the GEANT4 model of the HEIMDAL detector.

Geant4 model for Heimdal created by Irina Stefanescu, ESS Detector Group. First version created in 2016. 

Compilation successful with Geant4-11.0.2, newer versions not tested. 

For details on the simulation strategy see paper ***Performance study of the Jalousie detector baseline design for the ESS thermal powder diffractometer HEIMDAL through GEANT4 simulations***

https://iopscience.iop.org/article/10.1088/1748-0221/14/10/P10020

Screenshots of drawings are taken from the CDT presentation for CDR and the Heimdal detector manual. 

Known issues: 

- for-loops start at 1, not 0
- definition of variable length arrays 

Usage:

Compile the code by executing the script ***compile_heimdal_cmake.sh***

Run the code with visualisation: ./Heimdal -i

Run the code without visualisation: ./Heimdal run.mac
The neutron data is saved in the output file myfile_info.txt

Data analysis with ROOT. 

Scripts:

CreateHeimdalTree.C  ==> it converts the neutron data saved in the myfile_info.txt into a ROOT tree. 

analysis_heimdal.C. ==> data analysis

ReadLookupTable.C. 
