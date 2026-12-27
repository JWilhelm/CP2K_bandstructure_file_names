# File names of the band structure section of CP2K

Inputs and outputs for a pull request to CP2K (issue cp2k/cp2k#7502): the result files of `PROPERTIES%BANDSTRUCTURE` had fixed names, so two calculations in one folder overwrote each other's results. With the pull request, the names begin with the project name.

## MoS₂ monolayer, two calculations in one folder

DFT (PBE) with spin-orbit coupling, k-point meshes 6×6 and 12×12, project names `MoS2_6x6` and `MoS2_12x12`. Both calculations ran one after the other in the same folder.

- `MoS2/current_CP2K_master`: only the results of the second calculation remain.
- `MoS2/with_the_pull_request`: the results of both calculations are there. The files of the 12×12 calculation are identical to those of the current CP2K master.

The files `*.err` contain the wall time (4 MPI ranks with 4 threads each). The restart files are left out.

## Choice of the names

`Floquet_file_names` contains one calculation for each way to set the names (input `Floquet_KP.inp` of the CP2K regression tests):

- `FILENAME_run1`: `FILENAME run1` gives `Floquet_KP-run1-...`
- `FILENAME_with_folder_run1`: `FILENAME ./run1` gives `run1-...`
- `FILENAME_sub`: `FILENAME sub/` gives `sub/Floquet_KP-...`
- `FILENAME_equal_sign_stops`: `FILENAME =x` stops with an error message, because one name is not enough for several files
- `RESULT_FILES_OFF_stops`: `RESULT_FILES OFF` stops with an error message, because the files are always written
- `Floquet_name_given_in_the_input`: `FLOQUET_DOS_FILE_NAME MY_DOS` keeps this name

`change_of_the_code.diff` is the change of the CP2K source code.
