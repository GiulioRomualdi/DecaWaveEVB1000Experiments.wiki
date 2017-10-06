In order to process data in MATLAB [this](https://github.com/GiulioRomualdi/DecaWaveEVB1000Experiments/archive/master.zip) set of scripts
for MATLAB is required.  
In the following it is assumed that the scripts have been downloaded and extracted in a directory `$SCRIPTS_HOME`.  
To start processing data

1. Change directory to `$SCRIPTS_HOME` within MATLAB and run
   ```Matlab
   init
   ```

2. Change directory to `$SCRIPTS_HOME/trilateration` and run
   ```Matlab
   compile
   ```
   in order to compile the trilateration algorithms written in C.

## How to evaluate the position of the anchors from autoranging data
Run the following command
```
anchor_position = eval_anch_pos(autoranging)
```
where:
* `autoranging`: is the struct containing the [autoranging data](Data-loading-on-MATLAB#how-to-load-autoranging-data)

The `anchor_position` struct will contain the following fields
  * `joined`: (if `autoranging.joined` is present) is a matrix containing the position of the anchors evaluated from the ranges collected during the autoranging procedure;
  * `tag`: (if `autoranging.tag` is present) is a matrix containing the position of the anchors evaluated from the ranges collected using the _Tag Over Anchor_ procedure;
  * `laser`: (if `autoranging.laser` is present) is a matrix containing the position of the anchors evaluated from the ranges measured manually using a laser distance measurer.

## How to evaluate the trilateration from the ranges collected during a trilateration experiment
Run the following command
```
trilateration = trilateration_all_types(path, anchor_position)
```
where:
* `path`: is the struct containing the [ranges between the tag and all the anchors](Data-loading-on-MATLAB#how-to-load-the-ranges-between-the-tag-and-all-the-anchors-collected-during-a-trilateration-experiment)
* `anchor_position`: is the struct containing the [position of the anchors](Data-processing-on-MATLAB#how-to-evaluate-the-position-of-the-anchors-from-autoranging-data)

The `trilateration` struct will contain the following fields:
   * `joined`: (if `anchor_position.joined` is present) is a struct that contains the results of trilateration evaluated using the position of the anchors `anchor_position.joined`;
   * `tag`: (if `anchor_position.tag` is present) is a struct that contains the results of trilateration evaluated using the position of the anchors `anchor_position.tag`;
   * `laser`: (if `anchor_position.laser` is present) is a struct that contains the results of trilateration evaluated using the position of the anchors `anchor_position.laser`.

Each of the fields above contains the following fields:
   * `dw`: is a struct containing the results of the trilateration performed with the DecaWave algorithm;
   * `dw_cycle`: is a struct containing the results of the trilateration performed with a modified DecaWave algorithm;
   * `algebraic`: is a struct containing the results of the trilateration performed with the algebraic algorithm.

Each of the fields above contains the following fields:
   * `x`: _x_ components of the path;
   * `y`: _y_ components of the path;
   * `z`: _z_ components of the path.
	