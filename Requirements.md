# Requirements
In order to collect autoranging, ranges or trilateration data the following _things_ are necessary:
* five or more DecaWaveEVB1000, four of these will be used as **anchors** and the others are used as a **tag**;
* Computers;
* Software depending on the type of the experiment:
  * The _autoranging_ results can be collected with the [3D Viewer](https://github.com/xEnVrE/DecaWaveEVB1000Viewer);
  * The ranges evaluated, by the anchors, during the _autoranging_ procedure can be collected using [this](https://github.com/GiulioRomualdi/DecaWaveEVB1000Experiments/blob/master/data_acquisition/read_from_serial.py) python script;
  * The ranges evaluated by the __tag__ during the standard procedure can be collected using ICARO III software;
  * The results of the trilateration can be collected with the [3D Viewer](https://github.com/xEnVrE/DecaWaveEVB1000Viewer).