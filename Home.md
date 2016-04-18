Welcome to the gesturebot wiki!

### Documentation

* [Arduino website](https://www.arduino.cc/)
* [C# Documentation](https://msdn.microsoft.com/en-us/library/618ayhy6.aspx)
* [Kinect C# Samples](https://msdn.microsoft.com/en-us/library/hh855377.aspx)

### Protocol for USB

* `move <number>`
  * **-100 to -1**: Backward
  * **0**: Stop
  * **1 to 100**: Forward
* `left <number>`
  * **0-89**: Speed
  * **90**: Stop
* `right <number>`
  * **0-89**: Speed
  * **90**: Stop
* `circle <number>`
  * **-100 to -1**: Left?
  * **0**: Stop
  * **1 to 100**: Right?