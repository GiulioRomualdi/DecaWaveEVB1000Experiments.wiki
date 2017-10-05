# Data visualization on Matlab
In this section the procedure necessary to shown the data collected is explained.

## How to plot the autoranging ranges
Call `plot_a2a_histograms(autoranging);` function  
where `autoranging` is the struct presented [here](Data-Loading#load-data)

## How to plot the 3D Path
In order to plot the 3D Path the following instruction must be run  
In order to draw the ground plane and the the anchors call
```Matlab
draw_world(anchor_position, plane_height, Title);
```
where:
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