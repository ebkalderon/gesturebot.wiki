Welcome to the gesturebot wiki!

### Documentation

* [Arduino website](https://www.arduino.cc/)
* [C# Documentation](https://msdn.microsoft.com/en-us/library/618ayhy6.aspx)
* [Kinect C# Samples](https://msdn.microsoft.com/en-us/library/hh855377.aspx)

### Protocol for USB

* `move <number>`
  * **0-89**: Forward
  * **90**: Stop
  * **91-180**: Backward
* `left <number>`
  * **0-89**: Speed
  * **90**: Stop
* `right <number>`
  * **0-89**: Speed
  * **90**: Stop
* `circle <number>`
  * **0-89**: Left?
  * **90**: Stop
  * **91-180**: Right?