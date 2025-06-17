These instructions refer to how to install DFTB+, run calculations and do Theodore analysis on these calculations. 

In order to run DFTB+ you need to install DFTB+ from the following Github page: 
https://github.com/vanderhe/dftbplus/tree/unlockCamLinrespCasida


NB: You cannot just use the Conda installation as this does not contain recent additions. 
In order to have installation the following module must be loaded 


module load FlexiBLAS/3.2.0-GCC-11.3.0 module load FFTW.MPI/3.3.10-gompi-2022a 

In order to run DFTB+ on a submission script the following statements must be included in the submission script


module load FlexiBLAS/3.2.0-GCC-11.3.0 module load FFTW.MPI/3.3.10-gompi-2022a 


export PATH=$PATH:directory_dftb+_installed/install/bin

 export CPATH=$CPATH:/directory_dftb+_installed/install/include 


export LIBRARY_PATH=$LIBRARY_PATH:directory_dftb+_installed/install/lib64 export 

LD_LIBRARY_PATH=$LD_LIBRARY_PATH:directory_dftb+_installed/install/lib64 


Once you have loaded the relevant modules to run DFTB+ completed you need to generate a dftb+ input file and download the opv skf file parameters from the Frost group Github page. 

All of these can be found on the Frost Group Github page https://github.com/Frost-group/Y6_Ru_Upconversion.git) in the 
DFTB+_OPV_Key_scripts. 

The folder contains two subfolders DFTB+_files and Theodore_analysis.


 DFTB+_files folder contains the opv-parameter skf and spin-constant files ([opv-1-0.zip]  and example scripts to run DFTB+ calculations on the Y6 dimers [Example_scripts.zip] including saving all relevant files for Theodore analysis. 


Theodore_analysis folder contains the key scripts need to run the Theodore analysis on the calculations




