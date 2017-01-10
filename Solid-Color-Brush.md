The _SolidColorBrush_ is one of the default brushes provided by CUE.NET.  
By just returning a single color for all LEDs it's the simplest brush imaginable.

A _SolidColorBrush_ only needs to now about it's color, which is provided as constructor-parameter or by using the _Color_-Property.
```C#
SolidColorBrush solidColorBrush = new SolidColorBrush(Color.White);
```

> To make it easier to use the _SolidColorBrush_, you can explicit cast it from any _CorsairColor_ or System.Drawing.Color.