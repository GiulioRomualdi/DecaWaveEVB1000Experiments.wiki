## How to evaluate the anchor position from ranges
Run the following command
```
anchor_position = eval_anch_pos(autoranging)
```
where:
* `autoranging`: is the struct presented here (TODO)
* `anchor_position`: is a struct that contains the cartesian position of the anchors and it is organized as follows:
  * `joined`: (if present) is a matrix that contains the anchor position evaluated from the ranges collected using the **anchors** measurements;
  * `tag`: (if present) is a matrix that contains the anchor position evaluated from the ranges collected using the **tag** measurements;
  * `laser`: (if present) is a matrix that contains the anchor position evaluated from the ranges collected using the **laser** measurements.

## How to evaluate the anchor position from ranges
Run the following command
```
trilateration = trilateration_all_types(path_ranges, anchor_position)
```
where:
* `path_ranges`: is the struct presented here (TODO)
* `anchor_position`: is the struct presented here (TODO)
* `trilateration`: is a struct that contains the cartesian position of the tag and it is organized as follows:
   * `joined`: (if present) struct that contains the results of trilateration evaluated using the anchor position obtained by the ranges measured by the anchors;
   * `tag`: (if present) struct that contains the results of trilateration evaluated using the anchor position obtained by the ranges measured by the tag;
   * `laser`: (if present) struct that contains the results of trilateration evaluated using the anchor position obtained by the ranges measured with the laser.  

   Every filed above contains:
     * `dw`: struct that contains the results of trilateration evaluated using the standard DecaWave trilateration algorithm;
     * `algebraic`: struct that contains the results of trilateration evaluated using the an algebraic trilateration algorithm;
     * `dw_cycle`: struct that contains the results of trilateration evaluated using a modified DecaWave trilateration algorithm.  

   Every filed above contains:
     * `x`: _x_ component of the path;
     * `y`: _y_ component of the path;
     * `z`: _z_ component of the path.
	