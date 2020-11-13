### Libre value smoothed with xDrip4iOS.

Libre values are usually not smooth. Goal is to smoothen the values.

Smoothening happens on the first 16 per minute values that the Libre sends.

Also the 32 per 15 minutes values will be smoothed but these will only be used if the app did not read values for more than 15 minutes.

If enabled, then xDrip4iOS uses Savitzky Golay with filterwidth 5 which is quite an agressive smoothing. When smoothing the values of 8 hours (maximum amount of readings that Libre can send), high peaks (or dips) may be strongly flattened.
This would only be applicable if Libre hasn't been read for longer period.
If the Libre is read every 5 minutes, then the smoothing of peaks will be less because it's per minute. 
When processing the last reading, then we don't know yet that the reading is a peak (or dip). The algorithm assumes that the readings will continue to go up or down at the same speed as the last 5 minutes. As a result, when reading every 5 minutes, smoothing will be less

The smoothing needs to be enabled in the developer settings.

Before using the resulting values, the existing readings of the last 10 minutes will be deleted, and then recreated using the  new smoothed values. This is done to come with a more accurate result, because the resulting values at 10 and 5 minutes are smoothed based a full range of readings (and not values based on linear regression)

### Sample smoothing result for 15 minutes of readings

This is an example of smoothing of 15 minutes of readings.

![image 1](https://user-images.githubusercontent.com/13840461/98273125-30d6c580-1f92-11eb-8337-c3be5df78e9a.png)

![image 2](https://user-images.githubusercontent.com/13840461/98273241-54017500-1f92-11eb-8fbb-002ca1f87be5.png)

![image 3](https://user-images.githubusercontent.com/13840461/98273561-b35f8500-1f92-11eb-8c6d-2f80ca9b6e04.png)

![image 4](https://user-images.githubusercontent.com/13840461/98273395-801cf600-1f92-11eb-9c3a-36d98eed1af1.png)

![image 6](https://user-images.githubusercontent.com/13840461/98273446-8f9c3f00-1f92-11eb-8950-51d0a23ccff4.png)

![image 7](https://user-images.githubusercontent.com/13840461/99123864-5ce0ef00-2601-11eb-9493-3437548cd240.png)

![image 8](https://user-images.githubusercontent.com/13840461/99124840-37ed7b80-2603-11eb-9f17-346997141b4b.png)

![image 9](https://user-images.githubusercontent.com/13840461/99123942-800b9e80-2601-11eb-88ad-15571712f7b2.png)

![image 10](https://user-images.githubusercontent.com/13840461/99123990-93b70500-2601-11eb-8ed4-2977491f8959.png)
