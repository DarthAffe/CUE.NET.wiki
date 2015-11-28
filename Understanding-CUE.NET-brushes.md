In CUE.NET a brush is used to apply colors to a _KeyGroup_.  
Usually the calculation of the color for a specific key is based on a [gradient](https://github.com/DarthAffe/CUE.NET/wiki/Understanding-CUE.NET-gradients) but there is no need to for this.  

Typically a brush consists of some color information and a shape or something similar that defines how the brush colors keys.  

> The whole software-design of CUE.NET is built around brushes so you should use them for every coloring you do.  

CUE.NET provides by the default four gradients:
* [Solid-Color-Brush](https://github.com/DarthAffe/CUE.NET/wiki/Solid-Color-Brush)
* [Linear-Gradient-Brush](https://github.com/DarthAffe/CUE.NET/wiki/Linear-Gradient-Brush)
* [Radial-Gradient-Brush](https://github.com/DarthAffe/CUE.NET/wiki/Radial-Gradient-Brush)
* [Random-Color-Brush](https://github.com/DarthAffe/CUE.NET/wiki/Random-Color-Brush)

Of course you can always implement [your own brush](https://github.com/DarthAffe/CUE.NET/wiki/Implementing-an-own-brush).

### Using brushes
Currently there are two ways of using brushes:  

* Directly apply the brush to any _KeyGroup_ you like (including the keyboard itself). This can be done simply by setting the _Brush_-Property.  
```C#
IBrush brush = new SolidColorBrush(Color.White);
keygroup.Brush = brush;
```

* As part of an [effect](https://github.com/DarthAffe/CUE.NET/wiki/Understanding-CUE.NET-effects).