The parameter file has the following content
```
base_folder: "/folder/to/input-data/"
output_folder: "/folder/to/output/"

key_file: "/path/to/key_file.csv"

number_of_cells_per_file: 100
number_of_cells_per_condition: 300


condition_order: ["control", "condition_1", "condition_2"]

min_track_length: 12 # minimum track length in frames
time_lag: 8 # interval for velocity computation in frames
single_time_point_evaluation: 41 


start_phase_2: 82 # start of phase 2 in frames 
end_phase_1: 120 # end of phase 1 in frames 

#parameters to save storage
decimal_places : 3
```

This is the description for creating the key file.

experimentID | filename	color | treatment | condition |	frame_per_hour | date      |
| -----------|:--------------:| ---------:| ---------:|---------------:|----------:|
| 1          | file-1-1.csv     | siCtrl  | 6 dyn/cm2 | 12             | 06-06-2024|
| 1          | file-1-2.csv     | siCtrl  | 6 dyn/cm2 | 12             | 06-06-2024|
| 2          | file-2-1.csv     | siRNA   | 6 dyn/cm2 | 12             | 07-06-2024|
| 2          | file-2-2.csv     | siCtrl  | 6 dyn/cm2 | 12             | 07-06-2024|