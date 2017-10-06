In order to **collect** data from the DecaWave EVB1000 system the following are required:
* four DecaWaveEVB1000 acting as **anchors**;
* one or more DecaWaveEVB1000 acting as **tags**;
* computer(s) with USB port(s);
* several sw applications depending on the type of data to be collected:
  * ranges between the anchors recorded by the anchors during the autoranging procedure can be collected using [this](https://raw.githubusercontent.com/GiulioRomualdi/DecaWaveEVB1000Experiments/master/data_acquisition/read_from_serial.py) Python script;
  * ranges between the tag and the anchors can be collected during a trilateration experiment using the same script as above or the Simulink based ICARO III software;
  *  position of the anchors, position/estimate of a tag can be collected using the [3D Viewer](https://github.com/xEnVrE/DecaWaveEVB1000Viewer).

In order to **load**, **process** and **plot** data the following are required:
* MATLAB;
* A set of MATLAB [scripts](https://github.com/GiulioRomualdi/DecaWaveEVB1000Experiments/archive/master.zip).