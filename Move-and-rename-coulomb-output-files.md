
An assistant script `mvclbfiles.sh` developed to move and rename all output files in specific directories on coulomb home directory.

You must first set `CLB34_HOME` variable the path to coulomb home directory,
etc. `$ export CLB34_HOME=${HOME}/coulomb34`

__Usage__: `$ ./mvclsbfiles.sh <inputdata>`
`<inputdata>` is the code as mentioned in the main script above.

__Files, rename and move:__
```
1. `coulomb_out.dat`  -> `/gmt_files/<inputdata>-coulomb_out.dat`
```
_Fault geometry files_
```
2. `gmt_fault_calc_dep.dat` -> `/gmt_files/<inputdata>-gmt_fault_calc_dep.dat`

3. `gmt_fault_map_proj.dat` ->  `/gmt_files/<inputdata>-gmt_fault_map_proj.dat`

4. `gmt_fault_surface.dat`  -> `/gmt_files/<inputdata>-gmt_fault_surface.dat`
```
_GPS displacements_
```
5. `/output_files/GPS_output.csv` -> ` /gps_data/<inputdata>-gps.disp`
```
_Stress change files_
```
6. `/output_files/Cross_section.dat` ->  `/output_files/<inputdata>-Cross_section.dat`

7. `/output_files/dcff.cou` ->  `/output_files/<inputdata>-dcff.cou`

8. `/output_files/dcff_section.cou` -> `/output_files/<inputdata>-dcff_section.cou`

9. `/output_files/dilatation_section.cou` -> `/output_files/<inputdata>-dilatation_section.cou`

10. `/output_files/Focal_mech_stress_output.csv` -> `/output_files/<inputdata>-Focal_mech_stress_output.csv`
```
_Strain output files_
```
11. `/output_files/Strain.cou` -> `/output_files/<inputdata>-Strain.cou`
```