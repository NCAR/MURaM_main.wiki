In the development repo, different versions of MURaM are organized under different branch names. Usually the branch will be named after the main feature of the version of the code.
After obtaining the latest repo, run the branch command to see the list of branches. Then contact the code developer to decide which branch is proper for the desired use.

## Directory Structure
```
example_defs  lib        Makefile    PCAST.md      README  src      TEST
include       Make_defs  python_codes  RUNDIR  tausort  Wittmann_cpp
```
The most relevant folders are the following:
- **example_defs**: example files for Make_defs
- **include**: header files for MURaM code.
- **lib**: it holds the CFD library, which is a main component of the MURaM code.
- **Make_defs**: all the info of the local programming environment are specified here.
- **Makefile**: master Makefile, and should not be changed, all the changeable information is in Make_defs file.
- **PCAST.md**: contains instructions on how to set up PCAST. PCAST are a group of PGI compiler features of automated debugging(by comparing the results computed on host and on device.).
- **python_codes**: store all the Python helper codes, including the Python code to prepare the field data.
- **python_codes**: contains a set of python scripts to generate some field data for the input files.
- **README**: a concise description of how to run MURaM code.
- **RUNDIR**: contains some necessary data files for running MURaM code.
- **src**: contains all source code of MURaM, the rt folder holds all the rt source codes. And the final executable, mhd3d.x, is generated here, too.
- **tausort**: contains data files
- **TEST**: contains test case and validation Python scripts. Each test run has its own folder under theTEST folder, and usually is named after the dimension and problem size. Usually the whole test run folder is copied to here, then the job script is placed here, too. During the test run, the executable mhd3d.x should be copied to here, too.
- **Wittmann_cpp**: contains source code of Wittmann EOS method.

