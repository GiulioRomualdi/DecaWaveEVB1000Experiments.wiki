# Data visualization on Matlab
In this section the procedure necessary to shown the data collected using the Viewer is explained.
This example is organized in the following subsection:
1. Directory prepration
2. Script useful to load data from files
3. Plot the 3D path
4. Plot the x, y and z component of the path 

## Prepare the directory
Prepare a directory for the experiment that contains the following files:
* \*_tpr.csv files produced by the 3D Viewer that contains the x, y and z position of the Tag during a trilateration experiment
* \*_apr.csv files produced by the 3D Viewer that contains the Cartesian position of each anchors.

## Load data
1. In order to add all necessary directory to the search path run `init` into the MATLAB Command Window;
2. enter in the experiment directory 
3. launch `anchor_position = load_anchor_position('apr.csv')` to load the position of the anchors. `anchor_position` is a matrix that contains the Cartesian position of the anchors;
4. run `trilateration = load_data_paths_trilateration('tpr.csv')` to load the trilateration data.  `trilateration` is a struct that contains the x, y and z position for each tag, more specifically it is organized
      * `tag_i`: where i is the tag id (e.g. 0, 1 ...)
         * `x`: the x coordinate
         * `y`: the y coordinate
         * `z`: the z coordinate

## 3D Path
In order to plot the 3D Path the following instruction must be run
Run the command
```Matlab
draw_world(anchor_position, plane_height, Title);
```
where the:
  * `anchor_position` is the matrix that contains the Cartesian position of the anchors;
  * `plane_height` height of the common plane between the anchor AO, A1 and A2;
  * `Title` string of the Title.

The following command draw the 3D path 
```
plot_path(x, y, z, plane_height, skip_frames, Legend)
```
where:
  * `plane_height` height of the common plane between the anchor AO, A1 and A2;
  * `skip_frames` number of the frame that will no be drawn.

An example is shown:
```Matlab
Title = 'Trilateration comparison using autoranging';
plane_height = 1.9;
draw_world(anchor_position, plane_height, Title);
for tag_id = fields(trilateration)'
    plot_path(trilateration.(tag_id{:}).x,...
              trilateration.(tag_id{:}).y,...
              trilateration.(tag_id{:}).z,...
              plane_height, 1, tag_id{:});
end
```
## Plot Cartesian Component
Each Cartesian component can be plotted using 
```Matlab
plot_component(data, skip_frames, Title, y_axis_label, Legend)
```
where:
  * `data` is the vector of the interesting Cartesian component;
  * `skip_frames` number of the frame that will no be drawn;
  * `Title` is the Title of the figure;
  * `y_axis_label` is the label printed on the y axis;
  * `Legend` is the legend associated to the data.

In the following example the _x_ component of the trilateration experiment of the Tag 0 and Tag 1 is shown
```Matlab
component = 'x';
figure;
hold on;
plot_component(trilateration.tag_0.(component), 1, ...
    'Trilateration coordinates', component, 'Tag 0')
plot_component(trilateration.tag_1.(component), 1, ...
    'Trilateration coordinates', component, 'Tag 1')
```