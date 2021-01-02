### Libre value smoothed with xDrip4iOS.

Libre values are usually not smooth. Goal is to smoothen the values.
xDrip4iOS uses Savitzky Golay algorithm as explained [here](http://195.134.76.37/applets/AppletSmooth/Appl_Smooth2.html#:~:text=Savitzky%2DGolay%20algorithm,the%20new%20smoothed%20data%20point.)

Smoothening is done in two steps: 

1. First the per minute values are smoothed. Libre always sends per minute values for the latest 16 minutes. Previous readings will be stored, up to maximum 64, as a result the 64 latest per minute readings will be smoothed. Here a filterWidth of 5 is used, and applied 2 times.
1. A Kalman filter is applied with noiseFilter 2.5. This still needs further testing, the code can be found here : https://github.com/JohanDegraeve/xdripswift/blob/5494500adc9c94d228596c2a282e83e1ed94470a/xdrip/BluetoothTransmitter/CGM/Libre/Utilities/LibreSmoothing.swift#L37
1. As a second step, smooth per 5 minutes : every value in the range of 16 (up to 64) per minute readings, will be smoothed with values from 5, 10, 15 minutes before and 5, 10, 15 minutes after, with a filterWidth of 3, and applied 3 times.
The reason to do an additional smoothing per 5 minutes, is because in the end, xDrip4iOS will only show a reading every 5 minutes, and not per minute.

Also the 32 per 15 minutes values will be smoothed but these will only be used if the app did not read values for more than 15 minutes. Here the filterWidth is 4, which is quite agressive. When smoothing the values of 8 hours (maximum amount of readings that Libre can send), high peaks (or dips) may be strongly flattened.
This would only be applicable if Libre hasn't been read for longer period.
If the Libre is read every 5 minutes, then the smoothing of peaks will be less because it's per minute. 

When processing the last reading, then we don't know yet that the reading is a peak (or dip). The algorithm assumes that the readings will continue to go up or down at the same speed as the last 5 minutes. As a result, the last reading may still not be very well smoothed.

The smoothing needs to be enabled in the developer settings.

Before using the resulting values, the existing readings of the last 21 minutes will be deleted, and then recreated using the  new smoothed values.

### here some final results.

![image 11](https://user-images.githubusercontent.com/13840461/100526947-15945a00-31ce-11eb-8418-0e9f7b903fa7.jpg)

![image 11](https://user-images.githubusercontent.com/13840461/100526964-365caf80-31ce-11eb-84c3-12d9043076d4.jpg)

### Sample smoothing result for 15 minutes of readings

This is an example of smoothing 15 minutes of readings (just as an example to show how it's done)

![image 1](https://user-images.githubusercontent.com/13840461/98273125-30d6c580-1f92-11eb-8337-c3be5df78e9a.png)

![image 2](https://user-images.githubusercontent.com/13840461/98273241-54017500-1f92-11eb-8fbb-002ca1f87be5.png)

![image 3](https://user-images.githubusercontent.com/13840461/98273561-b35f8500-1f92-11eb-8c6d-2f80ca9b6e04.png)

![image 4](https://user-images.githubusercontent.com/13840461/98273395-801cf600-1f92-11eb-9c3a-36d98eed1af1.png)

![image 6](https://user-images.githubusercontent.com/13840461/98273446-8f9c3f00-1f92-11eb-8950-51d0a23ccff4.png)

![image 7](https://user-images.githubusercontent.com/13840461/99123864-5ce0ef00-2601-11eb-9493-3437548cd240.png)

![image 8](https://user-images.githubusercontent.com/13840461/99124840-37ed7b80-2603-11eb-9f17-346997141b4b.png)

![image 9](https://user-images.githubusercontent.com/13840461/99123942-800b9e80-2601-11eb-88ad-15571712f7b2.png)

![image 10](https://user-images.githubusercontent.com/13840461/99123990-93b70500-2601-11eb-8ed4-2977491f8959.png)

### Important classes

https://github.com/JohanDegraeve/xdripswift/blob/master/xdrip/Extensions/Array.swift

Smoothing is applied in the function parseLibre1Data in https://github.com/JohanDegraeve/xdripswift/blob/master/xdrip/BluetoothTransmitter/CGM/Libre/Utilities/LibreDataParser.swift

There's additional processing in function processNewGlucoseData in https://github.com/JohanDegraeve/xdripswift/blob/master/xdrip/View%20Controllers/Root%20View%20Controller/RootViewController.swift

