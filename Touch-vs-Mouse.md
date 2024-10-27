***
**_A Touch Event and a Mouse Event are not same event._**
***

## What is the difference?
This is one of the hardest things to grasp when moving from a desktop development to mobile, is the understanding that there is no such thing as a "mouse" in the mobile development world. 
There are only touch events and unlike mouse events, touch events do **not** maintain state.


And that's it in a nutshell...

### Take note:
* There is no concept of a Left button events (i.e. Click, Down, Up etc)
* There is no concept of a Right button events (i.e. Click, Down, Up etc)
* There is no concept of Mouse Location Events (Hover etc)

## So how do we use Touch Events?
The good news is, a single touch event, `olc::GetTouch()` , can be likened to a `olc::GetMouse(0)` which means your simple fire and forget code will work the very same.
### For example:
* `olc::GetTouch().bPressed` can be executed the same as `olc::GetMouse(0).bPressed`
* `olc::GetTouch().bHeld` can be executed the same as `olc::GetMouse(0).bHeld`
* `olc::GetTouch().bReleased` can be executed the same as `olc::GetMouse(0).bReleased`


However that is where the likeness ends.

To use Touch Events in the OLOC PGE 2.0 Mobile simply execute `olc::GetTouch()` or `olc::GetTouchPos()` commands. You can also select which touch by passing the index of that touch, i.e.  `olc::GetTouch(1)` or `olc::GetTouchPos(1)` .


**_Always keep in mind that touch events do not maintain state._**

### For Example
* If a user places 1 finger on the screen:
  * The OS (Android/iOS) will intrepid this as Touch Event 0 or `olc::GetTouch()` / `olc::GetTouch(0)`
* If the user then places a second finger on the screen
  * The OS (Android/iOS) will intrepid this as Touch Event 1 or `olc::GetTouch(1)`
* If the user then places a third finger on the screen
  * The OS (Android/iOS) will intrepid this as Touch Event 2 or `olc::GetTouch(2)`
* And all is happy with the world until the user raises any finger
* The OS will then re-intrepid the touch events, and work out what is the most likely the new Touch Event 0 and Touch Event 1
* This means you can never rely on the state of your touch events and must code them without state
* i.e. Touch Event 0, could now become Touch Event 1 or Touch Event 2 becomes 1, **there is no state**

***
_**Note:** For OLC PGE 2.0 Mobile we leave the OS (Android/iOS) decide the order (index) of touch points. The OS developers have a team of people of who have the data and research to what the use is probably trying to do, and provide the best probably of which touch point is which._
***

## How do you develop for Touch Events?
The best place to start is to download and play with the [Pan and Zoom Demo](https://github.com/Johnnyg63/OLCPGEMobileVisualStudio/blob/master/Demos/PanAndZoomDemo.cpp)

This demo will give you a good oversight of how touch differs from mouse events and the power touch can bring to your game.

### Touch Gestures:
* When we want to control panning, we need two touch points to be set, as stated earlier the OS will work out which touch points are 0, 1, 2.
* Here we are detecting that the user has added a new Touch Point
```c++
if (GetTouch(1).bPressed && GetTouch().bHeld){...}
```
* We do not know yet if the user will be panning, zooming, swiping etc. 
* As touch points do not maintain state we need to temp store the current location 
``` c++
    fStartPanX = fMouseX;
    fStartPanY = fMouseY;
```
* We now need to manage the **Rate of Change**
``` c++
    m_StartTime = std::chrono::system_clock::now();
    m_CurrentTime = m_StartTime;
```

* Net we use some Geometry to work out the distance between to two points
```c++
fStartDistance = GetDistanceBetweenPoints(GetTouchPos(), GetTouchPos(1));

float GetDistanceBetweenPoints(float x1, float y1, float x2, float y2)
{
    return std::sqrtf(std::powf((x2 - x1), 2) + std::powf((y2 - y1), 2));
}
```

* Finally we setup some variables needed for later
```c++
    fCurrentDistance = fStartDistance;
    fChangeDistance = 0.0f;
    fLastDistance = 0.0f;
```
### Example:
``` c++
// For panning, we need to capture the screen location when the user starts to pan...
if (GetTouch(1).bPressed && GetTouch().bHeld)
{
    fStartPanX = fMouseX;
    fStartPanY = fMouseY;

    // Let get out zoom params ready
    m_StartTime = std::chrono::system_clock::now();
    m_CurrentTime = m_StartTime;
    fStartDistance = GetDistanceBetweenPoints(GetTouchPos(), GetTouchPos(1));
    fCurrentDistance = fStartDistance;
    fChangeDistance = 0.0f;
    fLastDistance = 0.0f;
}

```
* Now that we have everything setup, lets handle the panning and zooming
* The panning is simple, we just enable Panning movement when both `(GetTouch().bHeld && GetTouch(1).bHeld)` are set
```c++
// ...as the mouse moves, the screen location changes. Convert this screen
// coordinate change into world coordinates to implement the pan. Simples.
if (GetTouch().bHeld && GetTouch(1).bHeld)
{
	fOffsetX -= (fMouseX - fStartPanX) / fScaleX;
	fOffsetY -= (fMouseY - fStartPanY) / fScaleY;

	// Start "new" pan for next epoch
	fStartPanX = fMouseX;
	fStartPanY = fMouseY;
``` 
* We could also use some Geometry to work out the center (centre USA) point to ensure a very accurate movement
```c++
olc::vi2d GetCenterPoint(olc::vi2d vPos1, olc::vi2d vPos2)
{
	return GetCenterPoint(vPos1.x, vPos1.y, vPos2.x, vPos2.y);
}

olc::vi2d GetCenterPoint(int x1, int y1, int x2, int y2)
{
	olc::vi2d cPoint;
	cPoint.x = (x1 + x2) / 2;
	cPoint.y = (y1 + y2) / 2;
	return cPoint;
}
```





### Pan and Zooming:
To make life easier for you, we have incorporated the touch Panning & Zooming into the [olcPGEX_TransformedView.h](https://github.com/Johnnyg63/OLCPGEMobileVisualStudio/blob/master/Extensions/olcPGEX_TransformedView.h) extension for you. 
However if you like to learn more on how this works, again please download and play with the [Pan and Zoom Demo](https://github.com/Johnnyg63/OLCPGEMobileVisualStudio/blob/master/Demos/PanAndZoomDemo.cpp)


The below code is from the [olcPGEX_TransformedView.h](https://github.com/Johnnyg63/OLCPGEMobileVisualStudio/blob/master/Extensions/olcPGEX_TransformedView.h) 



```c++
void TransformedView::HandlePanAndZoomTouch(const float fZoomRate, const bool bPan, const bool bZoom)
{
	const auto& vTouch = pge->GetTouchPos();
	if (bPan)
	{
		if (pge->GetTouch().bReleased && pge->GetTouch(1).bPressed) return; // Edge case, helps stops the screen from jumping

		if (pge->GetTouch().bHeld && pge->GetTouch(1).bPressed)
		{
			fStartDistance = GetDistanceTouchPoints(pge->GetTouchPos(), pge->GetTouchPos(1));
			fCurrentDistance = fStartDistance;
			fChangeDistance = 0.0f;
			fLastDistance = 0.0f;
			StartPan(vTouch);
		}

		if (pge->GetTouch().bHeld && pge->GetTouch(1).bHeld) UpdatePan(vTouch);
		if (pge->GetTouch().bReleased || pge->GetTouch(1).bReleased) EndPan();


	}

	if (bZoom)
	{

		if (pge->GetTouch().bReleased && pge->GetTouch(1).bPressed) return; // Edge case, helps stops the screen from jumping

		if (pge->GetTouch().bHeld && pge->GetTouch(1).bPressed)
		{
			fStartDistance = GetDistanceTouchPoints(pge->GetTouchPos(), pge->GetTouchPos(1));
			fCurrentDistance = fStartDistance;
			fChangeDistance = 0.0f;
			fLastDistance = 0.0f;
		}

		if (pge->GetTouch().bHeld && pge->GetTouch(1).bHeld)
		{
			// Get the current distance
			fCurrentDistance = GetDistanceTouchPoints(pge->GetTouchPos(), pge->GetTouchPos(1));

			// A little edge case fix, stops the screen from jumping
			if (fStartDistance == 0.0f) fStartDistance = fCurrentDistance;

			// Get the change in distance
			fChangeDistance = fCurrentDistance - fStartDistance;

			// Check if we have met the min distance, and some time has passed
			if (std::abs(fChangeDistance) >= fMinTouchDistance)
			{
				// Get the center point
				vCenterPoint = GetCenterPoint(pge->GetTouchPos(), pge->GetTouchPos(1));

				// Now we need to check if we are zooming in or out
				if (fChangeDistance > fLastDistance)
				{
					// Zooming out
					ZoomAtScreenPos(1.0f + fZoomRate, vCenterPoint);

				}
				if (fChangeDistance < fLastDistance)
				{
					// Zooming in
					ZoomAtScreenPos(1.0f - fZoomRate, vCenterPoint);
				}

			}

			fLastDistance = fChangeDistance;

		}



	}
}
```
