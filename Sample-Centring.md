### Sample centring

This page tries to cover the details of the sample centring mechanism. Currently there are two different algorithms implemented
* 3 Click method: the user must provide the desired centring positions
* Automatic centring: the sample is automatically cented (looking for the loop through ```lucid```)

#### 3 click

It is started from the user interface, the user clicks the corresponding button and a ```PUT``` request is made to ```/mxcube/api/v0.1/samplecentring/centring/start3click```, which in turns launches the centring method of the diffractometer (```MiniDiff.py```) with this line ```mxcube.diffractometer.start3ClickCentring()```.

If everything goes fine (no error so far), the algorithm will wait for the three centring positions (see ```sample_centring.center```), which are supplied by the user clicking on the image

  0. The centring algorithm is waiting: ```x, y = USER_CLICKED_EVENT.get()``` [Code](https://github.com/mxcube/HardwareObjects/blob/master/sample_centring.py#L129)
  1. User click ```SampleView.jsx:onClick``` which some logic for determining the purpose of the click (centring, measurement, none) 
  2. ```PUT``` request to ```'/mxcube/api/v0.1/samplecentring/centring/click``` with the point coordinates supplied in the url by ```clickPos={"x":'+x+',"y":'+ y+'}'```
  3. The server pass that info to the algorithm: ```mxcube.diffractometer.imageClicked(clickPosition['x'], clickPosition['y'])``` which clears the wait ```USER_CLICKED_EVENT.set((x,y))```  [Code](https://github.com/mxcube/HardwareObjects/blob/master/sample_centring.py#L110)
  4. The algorithm rotates 90 deg and wait for the next point  [Code](https://github.com/mxcube/HardwareObjects/blob/master/sample_centring.py#L136-137)

Once the three positions are supplied, the ```centred_pos``` is calculated and the sample is moved to that position. Finally _centringSuccessful_ signal es emitted.
 
#### Autocentring

Currently it is also started from the user interface, but it can be launched from the code. Since it is fully automatic the steps are simpler.

The user clicks the corresponding button and a ```PUT``` request is made to ```/mxcube/api/v0.1/samplecentring/centring/startauto```, which in turns launches the centring method of the diffractometer (```MiniDiff.py```) with this line ```mxcube.diffractometer.startAutoCentring()```. In this case, instead of the user, the ```lucid.find_loop``` supplies the three centring points.

#### Issues
* To be determine: the autocentring result has an offset, it locates the centre of the loop in the corner of the axis, not sure where it cames from, image dimension? pixelsPerMm? ...
* Add links to mxcube3 code (PR not done yet)