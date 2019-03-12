- [Summary](#summary)
- [protocol Calibrator](#protocolCalibrator)
- [extension Calibrator](#extensionCalibrator)
- [Available Calibrators](#availableCalibrator)
	- [Dexcom](#Dexcom)
	- [Libre 1](#Libre1)

# <a name="summary"></a>Summary

The algorithms folder has protocols and classes which define the Calibration. Only algorithms, no data storage.<br>
Also no read of access to data defined in other classes, the necessary data is passed when calling the functions.

For a new type of Sensor (only Libre and Dexcom at the moment), a new class needs to be created that conforms to the protocol Calibrator and then defines only the variables sParams and ageAdjustMentNeeded.<br>

To use the Calibrator, the functions are initialCalibration, createNewBgReading, createNewCalibration

# <a name="protocolCalibrator"></a>protocol Calibrator

Defines variables en functions.<br>
The variables need to be adopted by class that conform to the protocol.<br>
The variables are typical sensor type depenent :<br>

* <font color="#AC3EA4">var</font> sParams:<font color="#516374">SlopeParameters</font>{<font color="#AC3EA4">get</font>}<br>  //this variable defines sParams for type of sensor<br>
* <font color="#AC3EA4">var</font> ageAdjustMentNeeded:<font color="purple">Bool</font>{<font color="#AC3EA4">get</font>}<br> //age adjustment needed or not, which is not the case for Libre
<br>

# <a name="extensionCalibrator"></a>extension Calibrator

Following functions in protocol Calibrator are implemented in the extension Calibrator:<br>

* initialCalibration<br>
* createNewBgReading<br>
* createNewCalibration<br>

# <a name="availableCalibrator"></a>Available Calibrators

## <a name="Dexcom"></a>Dexcom

class DexcomCalibrator

## <a name="Libre1"></a>Libre1

class Libre1Calibrator
