### Libre values can be smoothed.

It uses Savitzky Golay with filterwidth which is quite an agressive smoothing. When smoothing for eg 8 hours (maximum amount of readings that Libre can send), high peaks (or dips) may be strongly flattened.
His would only be applicable if Libre hasn't been read for longer period.
If the Libre is read every 5 minutes, then it's only the last value that will be smoothed in a less agressive way

### Sample smoothing result for 15 minutes of readings



![image 1](https://user-images.githubusercontent.com/13840461/98273125-30d6c580-1f92-11eb-8337-c3be5df78e9a.png)

![image 2](https://user-images.githubusercontent.com/13840461/98273241-54017500-1f92-11eb-8fbb-002ca1f87be5.png)

![image 3](https://user-images.githubusercontent.com/13840461/98273561-b35f8500-1f92-11eb-8c6d-2f80ca9b6e04.png)

![image 4](https://user-images.githubusercontent.com/13840461/98273395-801cf600-1f92-11eb-9c3a-36d98eed1af1.png)

![image 6](https://user-images.githubusercontent.com/13840461/98273446-8f9c3f00-1f92-11eb-8950-51d0a23ccff4.png)


