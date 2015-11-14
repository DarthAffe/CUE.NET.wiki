CUE.NET needs to be initialized once **(and only once!)** before use.  
This can be done anytime (preferable at the application start) by calling  
```C#
CueSDK.Initialize();
```
After this you are free to work with the _KeyboardSDK_, _MouseSDK_ or _HeadsetSDK_ provided by the static _CueSDK_ class whenever you like.  

Since there could always be a problem while initializing CUE.NET you should catch the **_WrapperException_** and **_CUEException_** and check if the SDK you want to use is initialized.  

A full initialization block could look like this:
```C#
try
{
    CueSDK.Initialize();
    Debug.WriteLine("Initialized with " + CueSDK.LoadedArchitecture + "-SDK");

    CorsairKeyboard keyboard = CueSDK.KeyboardSDK;
    if (keyboard == null)
        throw new WrapperException("No keyboard found");
}
catch (CUEException ex)
{
    Debug.WriteLine("CUE Exception! ErrorCode: " + Enum.GetName(typeof(CorsairError), ex.Error));
}
catch (WrapperException ex)
{
    Debug.WriteLine("Wrapper Exception! Message:" + ex.Message);
}
```