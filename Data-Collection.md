In the following it is supposed that [this version](https://github.com/GiulioRomualdi/DecaWaveEVB1000/releases/tag/v1.0) of the DecaWaveEVB1000 firmware is used.
## How to collect ranges during the autoranging procedure
1. Before switching on any of the anchors be ready to execute on your computer(s) the following command 
   ```
   read_from_serial.py <filename> <serial_port>
   ```
   where
      * `read_from_serial.py` is a Python script ([download here](https://github.com/GiulioRomualdi/DecaWaveEVB1000Experiments/blob/master/data_acquisition/read_from_serial.py))
      * `filename` is the name of the output file. The following convention is recommended:
         * for the anchor A0 use `a2a_anch_0`;
         * for the anchor A1 use `a2a_anch_1`;
         * for the anchor A2 use `a2a_anch_2`.
      * `<serial_port>` is the the path of the serial port, .e.g. COM1 in Windows systems, /dev/ttyACM0 in *nix systems;  
   > On some Windows systems you may need to run the script as an Administrator to execute it succesfully.  

   > On *nix systems you may need to add your user to the group that owns the device file (e.g. /dev/ttyACM0) to 
     execute the script succesfully. However you can always run the script as a super user like
     ```
     sudo read_from_serial.py <filename> <serial_port>
     ```

2. Once the script has been launched it is possible to switch on the anchors by connecting their USB OTG port to the computer(s). It is important to run the script **before** switching on the anchor in order not to miss any range.  
Please note that the anchors can be switched on in **any** order. However any tag should be switched on **only after** the autoranging procedure is started;

3. When the autoranging procedure si completed it is possible to stop the script. The autoranging procedure is completed when each LCD display shows the text _Autoranging End_.

## How to collect the position of the anchors using the 3D Viewer
It is possible to collect the position of the anchors directly from the 3D Viewer. These positions are the results of the algebraic algorithm applied to the mean ranges between the anchors collected during the autoranging procedure.

1. Switch on all the anchors. Please note that the anchors can be switched on in **any** order. However any tag should be switched on **only after** the autoranging procedure is started;

2. If not switched on yet, turn on any tag by connecting its USB OTG (TODO: in the future the STM32F407 serial will be used) port to the computer;

3. Run the [3D Viewer](#) application (TODO: insert instruction on how to run the viewer);

4. Set the height of the common plane where the anchors A0, A1 and A2 are placed in the text box
_Plane height (m):_ and press _Set_;

5. Once the autoranging procedure is completed and the viewer has received the anchors position from the tag they will be displayed both graphically in the main canvas _Plot_ on the left and numerically in the tab _Anchors_ on the right;

6. In order to **collect the position of the anchors** enable the _record_ checkbox for the tag connected to the computer and press _Record_ in the tab _Connected Tags_ on the right. The viewer will record the _Anchor Position Reports_ coming from the serial port in a file of the form `dd_mm_yy_tag_i_apr.csv`;

7. Wait for some seconds and then stop the recording by pressing _Stop_.

## How to collect ranges during a trilateration experiment
> The Simulink based ICARO III can **also** be used to collect ranges during a trilateration experiment. Please refer to the internal documentation.

It is supposed that the autoranging procedure completed succesfully.

1. If not switched on yet, turn on the tag by connecting its USB OTG port to the computer;

2. When ready to capture the ranges from the tag to all the anchors run
   ```
   read_from_serial.py <filename> <serial_port>
   ```
   where:
      * `read_from_serial.py` is a Python script ([download here](https://github.com/GiulioRomualdi/DecaWaveEVB1000Experiments/blob/master/data_acquisition/read_from_serial.py))
      * `filename` is the name of the output file. The following convention is recommended:
         * for a generic trilateration experiment use any name , e.g `trilat_0`;
         * to collect ranges between anchors using the Tag Over Anchor procedure (refer to the work done by Federica Fioretti) use `a2a_tag_i` where `i` is the index, counting from 0, of the anchor over which the tag is placed.
      * `<serial_port>` is the the path of the serial port, .e.g. COM1 in Windows systems, /dev/ttyACM0 in *nix systems;

2. To stop data collection simply stop the script.

## How to collect the tag position/estimate using the 3D Viewer
It is possible to collect the position/estimate of the tag directly from the 3D Viewer. The positions is the result of the trilateration algorithm (DecaWave algorithm) applied to the ranges between the tag and the anchors using the position of the anchors obtained during the autoranging procedure. The estimate is the results of the Kalman filtering (TODO)  
It is supposed that the autoranging procedure completed succesfully.

1. If not switched on yet, turn on the tag by connecting its USB OTG (TODO: in the future the STM32F407 serial will be used) port to the computer;

2. Run the [3D Viewer](#) application (TODO: insert instruction on how to run the viewer);

3. Set the height of the common plane where the anchors A0, A1 and A2 are placed in the text box
_Plane height (m):_ and press _Set_;

4. Once the viewer starts receiving _Tag Position Reports_ and _Kalman Filter Reports_ from the serial port the result of the trilateration and estimate will be displayed both graphically in the main canvas _Plot_ on the left and numerically in the tab _Connected Tags_ on the right;

5. In order to **collect the trilateration and the estimate of the tag** enable the _record_ checkbox for the tag connected to the computer and press _Record_ in the tab _Connected Tags_ on the right. The viewer will record the _Tag Position Reports_ and _Kalman Filter Reports_ coming from the serial port in files of the form `dd_mm_yy_tag_i_tpr.csv` and `dd_mm_yy_tag_i_kmf.csv` respectively.

6. When done with the data collection press _Stop_.