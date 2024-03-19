> [!WARNING]
> Ensure you have created a `VoidPlugin` class, [linked here](https://github.com/Void-Crew-Modding-Team/VoidManager/wiki/VoidPlugin-Class), otherwise commands will not be loaded!

## Creation

The ModSettingsMenu class is used to add pages to the F5 menu, utilizing the UnityEngine IMGUI module. IMGUIs (Immediate Mode Graphical User Interface) are ways to handle GUIs purely through code. It isn't convenient for complicated GUIs, but handles simple interfaces well enough. No initialization is required, as the manager will find and instantiate all ModSettingsMenus classes.

To make use of this class, inherit from `VoidManager.CustomGUI.ModSettingsMenu` and reference `UnityEngine.IMGUIModule.dll`. It is recommended to add a using directive to `UnityEngine.GUILayout`.

```C#
using static UnityEngine.GUILayout;
using VoidManager.CustomGUI;

namespace MyNamespace
{
    class MyGUIClass : ModSettingsMenu
    {
        public override string Name()
        {
            //Page name.
            return "MyGUIClass";
        }

        public override void Draw()
        {
            //GUI Code...
        }

        public override void OnOpen()
        {
            //Code for menu open...
        }

        public override void OnClose()
        {
            //Code for menu close...
        }
    }
}
```

## Breakdown

Returns page name for display in the F5 menu.
```C#
public override string Name()
{
    return "MyName";
}
```

Display for the GUI, runs once every frame while GUI is active. Basic controls can be viewed in the example below. For Unity documentation on usable methods, look [here](https://docs.unity3d.com/Manual/GUIScriptingGuide.html).
```C#
bool ToggleBool = false;
float SliderFloat = 0f;
string TexFieldString = "";

public override void Draw()
{
    Label("MyLabel");
    
    if(Button("ButtonName"))
    {
        //Button code...
    }
    
    //Keep an eye on how you're reading output from the controls below, as they set the values of their variables every frame.

    ToggleBool = Toggle(ToggleBool, "Checkbox Label");

    //float HorizontalSlider(float inFloat, minSlider, maxSlider)
    SliderFloat = HorizontalSlider(SliderFloat, 0f, 1f);

    TextFieldString = TextField(TextFieldString)
}
```

The OnClose() and OnOpen() methods are pretty simple, executing every time the menu/window is opened or closed.
```C#
public override void OnOpen()
{
    //Opening code, could be used to instantiate data for display.
}

public override void OnClose()
{
    //Closing code, could be used to save temp values.
}
```