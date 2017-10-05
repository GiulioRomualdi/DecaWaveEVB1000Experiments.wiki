# Data collection
The following instruction are tested with the version [1.0](https://github.com/GiulioRomualdi/DecaWaveEVB1000/releases/tag/v1.0) of the Firmware of DecaWave EVB1000.
## How to collect ranges during autoranging procedures
In order to collect the ranges between the anchors during the _autoranging_ procedure the following instruction should be followed.
> In general the anchors can be turn on in **any** order. However the following order is recommended in order to collect every range during the autoranging procedure.
1. connect the 4-th anchor (A3) to a power bank;
2. connect the 3-th anchor (A2) to a PC (PC2);
3. connect the 2-nd anchor (A1) to a PC (PC1);
4. connect the PC (PC0) to the 1-st anchor (A0);
5. prepare a PC (PC_tag) for the tag
6. Run the following command in PC0, PC1, PC2 and PC3:
    ```Bash
    python read_from_serial.py filename COMxx
    ```
    where:
    * `read_from_serial.py` is the python [script](https://github.com/GiulioRomualdi/DecaWaveEVB1000Experiments/blob/master/data_acquisition/read_from_serial.py)
    * `COMxx` is the name of the serial port;
    * `filename` is the name of the file that will be saved by the script, the following convention is recommended:
      * for the **anchor** A2 use `a2a_anch_2`;
      * for the **anchor** A1 use `a2a_anch_1`;
      * for the **anchor** A0 use `a2a_anch_0`;
      * for the **tag** in an autoranging experiment `a2a_tag_i` filename should be used, where i is the index of the anchor where the tag is placed.
7. when the autoranging process is ended close close the scripts;

## How to collect the anchor position using 3D Viewer
The result of the autoranging procedure (i.e. the anchors Cartesian position) can be directly collected using the [3D Viewer](https://github.com/xEnVrE/DecaWaveEVB1000Viewer). The following instruction can be useful for a correct acquisition.
1. Turn on all the _anchors_ in every order;
2. connect the Tag to a computer and run the 3D Viewer application;
3. when the autoranging procedure is ended the anchor position are displayed;
4. check the _record_ checkbox and press the record button, an `*_apr.csv` file will be produced;
5. press the stop button and quit the software.

## How to collect ranges during the trilateration experiment
ICARO III can be used to collect ranges data during the trilateration procedure. 
Please refer to the internal documentation.

## How to collect the tag position using 3D Viewer
The result of the trilateration procedure (i.e. the tag Cartesian position) can be directly collected using the [3D Viewer](https://github.com/xEnVrE/DecaWaveEVB1000Viewer). The following instruction can be useful for a correct acquisition.
1. Turn on all the _anchors_ in every order;
2. connect the Tag to a computer and run the 3D Viewer application;
3. when the autoranging procedure is ended the tag position is displayed;
4. check the _record_ checkbox and press the record button, an `*_tpr.csv` file will be produced;
5. when the experiment is ended press the stop button and quit the software.