Ledgroups are one of the basic features of CUE.NET.  
They are used to group multiple LEDs together and apply [brushes](https://github.com/DarthAffe/CUE.NET/wiki/Understanding-CUE.NET-brushes) and [effects](https://github.com/DarthAffe/CUE.NET/wiki/Understanding-CUE.NET-effects) to them.  

By the default every device itself acts as a ledgroup containing all it's LEDs. Since the device-ledgroup is always handled first on updates it's especially useful to add a background.  

Every ledgroup implements the _ILedGroup_-interface:
```C#
public interface ILedGroup : IEffectTarget<ILedGroup>
{
    IBrush Brush { get; set; }
    int ZIndex { get; set; }
    IEnumerable<CorsairLed> GetLeds();
}
```

The LEDs the group is containing are returned by the _GetLeds_-method. You are also able to set the [brush](https://github.com/DarthAffe/CUE.NET/wiki/Understanding-CUE.NET-brushes) of the group through the _Brush_-property. To specify in which order groups are handled on updates, you can use the _ZIndex_-property. It defaults to 0, lower values will be handled first.   
In addition to that, a ledgroup is always qualified to be targeted by [effects](https://github.com/DarthAffe/CUE.NET/wiki/Understanding-CUE.NET-effects) since it's marked with the _IEffectTarget_-interface.

> If you plan to implement your own ledgroup you should derive the _AbstractLedGroup_-class. Everything (including everything effect related) except the calculation of contained LEDs will be handled there.

CUE.NET currently provides two ledgroups to work with:
#### ListLedGroup
The _ListLedGroup_ is designed to contain arbitrary LEDs. You can add or remove LEDs and check if a LED is contained by using the respective methods _AddLed_, _RemoveLed_ and _ContainsLed_.  
You can also merge any other ledgroups by calling the _MergeLeds_-method

#### RectangleLedGroup
This ledgroup calculates the contained LEDs by laying the specified rectangle over the device (this is only useful for keyboards) and include every LED which intersects with a higher percentage than specified in the _MinOverlayPercentage_-property [0.5 by default].  
If there are LEDs inside this rectangle you don't want to include, you can call the _exclude_-extension method afterwards which returns the respective _ListLedGroup_.