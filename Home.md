ParaDraw is a drawing tool for visual debugging. First, [add the package](https://github.com/Vavassor/ParaDraw?tab=readme-ov-file#getting-started). Then, drag the ShapeDrawer prefab into your scene. ShapeDrawer is in the folder `Packages/ParaDraw/Runtime/Prefabs`.

> :warning: On PC, to make lines show through nearby surfaces add the "Depth Light ParaDraw" prefab. This enables the [camera depth texture](https://docs.unity3d.com/Manual/SL-CameraDepthTexture.html). You don't need it if you already use any of the following.
> - A realtime directional light with shadows enabled.
> - The DepthGet prefab from [Poiyomi](https://poiyomi.com).
> - The Depth Light prefab in [Mochie's Unity shaders](https://github.com/MochiesCode/Mochies-Unity-Shaders).

## ShapeDrawer

`ShapeDrawer` is an [immediate-mode API](https://en.wikipedia.org/wiki/Immediate_mode_(computer_graphics)), meaning that you draw things on demand instead of creating objects up front. You can draw a sphere using the following [Udon Sharp](https://udonsharp.docs.vrchat.com/) script.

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

Add this `DrawSphereSample` behaviour to an object and add the shape drawer to the "Shape Drawer" property. When you play the game you should see a sphere.

![Screenshot 2024-06-19 143049](https://github.com/Vavassor/ParaDraw/assets/8423688/6a8e4315-d177-42a2-a6d5-36d53fd081aa)

By default, shapes are only drawn for a single frame. You can draw a shape for longer by passing a "duration" in seconds. This is useful for events like responding to user input. But watch out—if you use a longer duration and continuously draw in `Update`, it will stack many copies of the shape on top of each other!

The following draws the sphere for 3 seconds every time the "Use" button is pressed. (0.005f is the line width)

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

## Drawing Colliders And Raycasts

Lets say you're working on an interaction and it's misbehaving. So you want to draw the colliders in the user's line of sight to see what objects could possibly be interfering.

Below, when the player presses "Use" we use a [raycast](https://docs.unity3d.com/ScriptReference/Physics.RaycastNonAlloc.html) to get all colliders so we can draw them.

```
using UdonSharp;
using UnityEngine;
using VRC.SDKBase;
using VRC.Udon.Common;

public class DrawColliders : UdonSharpBehaviour
{
    public OrchidSeal.ParaDraw.ShapeDrawer shapeDrawer;

    private readonly RaycastHit[] raycastHits = new RaycastHit[16];

    public override void InputUse(bool value, UdonInputEventArgs args)
    {
        // Cast a ray in the direction we're looking when the player inputs "Use".
        var head = Networking.LocalPlayer.GetTrackingData(VRCPlayerApi.TrackingDataType.Head);
        var rayDirection = Vector3.Normalize(head.rotation * Vector3.forward);
        var rayOrigin = head.position + 0.15f * rayDirection;
        var hitCount = Physics.RaycastNonAlloc(rayOrigin, rayDirection, raycastHits, 10.0f);

        // Draw colliders. Also, find the furthest hit point so we can draw a ray to it.
        var maxDistance = float.MinValue;

        for (var i = 0; i < hitCount; i++)
        {
            var collider = raycastHits[i].collider;
            if (collider)
            {
                shapeDrawer.DrawWireCollider(collider, Color.yellow, 0.005f, 3.0f);
                maxDistance = Mathf.Max(raycastHits[i].distance, maxDistance);
            }
        }
        
        shapeDrawer.DrawRay(rayOrigin, maxDistance * rayDirection, Color.white, 0.005f, 3.0f);
    }
}
```

![Screenshot 2024-06-19 152633](https://github.com/Vavassor/ParaDraw/assets/8423688/98db1e66-8c57-4c1c-9229-73984fe46a32)

## Disabling Drawing

You can hide drawings at any time by simply disabling the `ShapeDrawer`! You can also create multiple layers of visualizations by using multiple `ShapeDrawer` objects, which can be enabled or disabled separately. The following example toggles the shape drawer when you press the "H" key. (alternate controls would be more convenient in VR)

```
using UdonSharp;
using UnityEngine;

public class DisableDrawer : UdonSharpBehaviour
{
    public OrchidSeal.ParaDraw.ShapeDrawer shapeDrawer;

    private void Update()
    {
        if (Input.GetKeyDown(KeyCode.H))
        {
            shapeDrawer.gameObject.SetActive(!shapeDrawer.gameObject.activeSelf);
        }
    }
}
```