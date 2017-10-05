# How to load data
## How to prepare the directory
Prepare a directory for the experiment that contains the following files:
* `*_tpr.csv`: files produced by the 3D Viewer that contains the x, y and z position of the Tag during a trilateration experiment
* `*_apr.csv`: files produced by the 3D Viewer that contains the Cartesian position of each anchors.
* `a2a_anch_i.csv`: files produced by the python script that contains the rages between the anchors collected during the autoranging procedure;
* `a2a_tag_i.csv`: files produced by the python script that contains the rages between the anchors collected by the _tag_ during the autoranging procedure.
* `laser_data.m`: file that contains the ranges between the anchors and the height of the common plane between the anchors A0, A1 and A3. An example is showed:
  ```Matlab
  function [autoranging, plane_height] = laser_data(autoranging)
    plane_height = 1.875;
    anchor3_height = 2.75;
    
    delta_h = anchor3_height - plane_height;
    autoranging.('r01').('laser') = 17.67;
    autoranging.('r02').('laser') = 11.80;
    autoranging.('r03').('laser') = sqrt(delta_h^2 + 9^2);
    autoranging.('r12').('laser') = 16.94;
    autoranging.('r13').('laser') = sqrt(delta_h^2 + 10.83^2);
    autoranging.('r23').('laser') = sqrt(delta_h^2 + 7.17^2);
  end
  ```
## Load data
1. In order to add all necessary directory to the search path run `init` into the MATLAB Command Window;
2. enter in the experiment directory ;
3. launch 
   ```Matlab
   anchor_position = load_anchor_position('apr.csv')
   ```
   to save in `anchor_position` the result of the autoranging procedure (i.e. the cartesian position of the anchors);
4. run 
   ```Matlab
   trilateration = load_data_paths_trilateration('tpr.csv')
   ``` 
   to save in the `trilateration` variable result of the trilateration experiment collected using the 3D Viewer.
5. run
   ```Matlab
   autoranging = load_data_anch_autoranging('a2a_anch_', autoranging);
   ``` 
   to load the ranges evaluated by the _anchors_ in the autoranging procedure collected using the [python script](https://github.com/GiulioRomualdi/DecaWaveEVB1000Experiments/blob/master/data_acquisition/read_from_serial.py)
   
6. run
   ```Matlab
   autoranging = load_data_tag_autoranging('a2a_tag_',autoranging);
   ``` 
   to load the ranges evaluated by the _tag_ in the autoranging procedure collected using the [python script](https://github.com/GiulioRomualdi/DecaWaveEVB1000Experiments/blob/master/data_acquisition/read_from_serial.py)
7. launch
   ```
   path = load_data_path_ranges('path.csv');   
   ``` 
   to load the ranges evaluated during the trilateration experiment collected using the [python script](https://github.com/GiulioRomualdi/DecaWaveEVB1000Experiments/blob/master/data_acquisition/read_from_serial.py)

All the functions called in this subsection can be find [here](https://github.com/GiulioRomualdi/DecaWaveEVB1000Experiments/tree/master/data_load_scripts) 

## Data structures
In this subsection the most important data structure are explained.  
The `trilateration` struct, that contains the x, y and z position for each tag, is organized:
* `tag_i`: where i is the tag id (e.g. 0, 1 ...)
   * `x`: the x coordinate
   * `y`: the y coordinate
   * `z`: the z coordinate

The `autoranging `struct, that contains the ranges measured during the autoranging procedure, is organized:
* `rij`: range between the anchor i and the anchor j
   * `tag`: measures collected using the __tag_over_anchor__ procedure;
   * `ai`: measures collected during the autoranging procedure **evaluated by the anchor Ai**;
   * `aj`: measures collected during the autoranging procedure **evaluated by the anchor Aj**;
   * `joined`: merge between `ai` and `aj`;
   * `laser`: measures written in the file `laser_data.m`.

Finally the `path` structure contains the ranges collected during a standard trilateration experiment and it is organized as follow:
* `r0`: range between the tag and the anchor 0;
* `r1`: range between the tag and the anchor 1;
* `r2`: range between the tag and the anchor 2;
* `r3`: range between the tag and the anchor 3.