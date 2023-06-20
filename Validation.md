The MURaM repo folder includes a set of Python scripts to validate the result of the MURaM run. 
The validation scripts reside in the folder `/MURaM_main/TEST`

The results from the test run will be compared to the master run. A group of variables from a certain number of time step are compared, including: 
```
'Density', 'Temperature', 'Velocity', 'Energy', 'Magnetic Field', 'Conduction', 'Q_Radiation', 'Q_Corona', 'Q_Ambipolar'
```
The validation code compares the data files under the `MURaM_main/TEST/Test_3D/3D/` from  the test run and the master run. The following are the steps of running the comparison between two runs:
 
- Edit the python script TEST/verify_lite_3D.py (Example: Running the Test_3D case for the CPU master as reference and comparing to the stable GPU branch)
- Edit the path variables to point to the 3D variable output folder in the test director:
```
path_ref='/glade/u/home/cmille73/reg_test/CPU_Master/ref/cheyenne/cpu/intel/MURaM_main/TEST/Test_3D/3D/'
path_test='/glade/u/home/cmille73/reg_test/val_test/MURaM_main/TEST/Test_3D/3D/'
```

- Edit the ‘iter’ variable to indicate which timestep’s output should be compare
`iter=50`

- Run to compare relative errors and L_inf norm errors between the 3D output:
             `python verify_lite_3D.py`


