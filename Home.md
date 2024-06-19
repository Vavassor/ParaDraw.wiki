ParaDraw is a drawing tool for visual debugging. First, [add the package](https://github.com/Vavassor/ParaDraw?tab=readme-ov-file#getting-started). Then, drag the ShapeDrawer prefab into your scene. ShapeDrawer is in the folder `Packages/ParaDraw/Runtime/Prefabs`.

## ShapeDrawer

ShapeDrawer is an [immediate-mode API](https://en.wikipedia.org/wiki/Immediate_mode_(computer_graphics)), meaning that you draw things on demand instead of creating objects up front. You can draw a sphere using the following [Udon Sharp](https://udonsharp.docs.vrchat.com/) script.

```
using UdonSharp;
using UnityEngine;

public class DrawSphereSample : UdonSharpBehaviour
{
    public OrchidSeal.ParaDraw.ShapeDrawer shapeDrawer;

    private void Update()
    {
        shapeDrawer.DrawWireSphere(transform.position, 1.0f, Color.green);
    }
}
```

Add this DrawSphereSample behaviour to an object and add the shape drawer to the "Shape Drawer" property. When you play the game you should see a sphere.

![Screenshot 2024-06-19 143049](https://github.com/Vavassor/ParaDraw/assets/8423688/6a8e4315-d177-42a2-a6d5-36d53fd081aa)

By default, shapes are only drawn for a single frame. You can draw a shape for longer by passing a "duration" in seconds. This is useful for events or momentary situations like responding to user input. Below we draw the sphere for 3 seconds every time the "Use" button is pressed. (0.005f is the line width)

```
using UdonSharp;
using UnityEngine;
using VRC.Udon.Common;

public class DrawSphereUseSample : UdonSharpBehaviour
{
    public OrchidSeal.ParaDraw.ShapeDrawer shapeDrawer;

    public override void InputUse(bool value, UdonInputEventArgs args)
    {
        shapeDrawer.DrawWireSphere(transform.position, 1.0f, Color.green, 0.005f, 3.0f);
    }
}
```