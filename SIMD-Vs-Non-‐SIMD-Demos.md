
***
_I would recommend reading [What is SIMD / NEON](https://github.com/Johnnyg63/OLCPGEMobileVisualStudio/wiki/What-is-SIMD-NEON%3F), as the DEMO here will greatly help you understand how all this SIMD/NEON stuff works, before reading the below, of course if you have already read it then just ignore this message._
***

## DEMOS
There are two demos you can download and compare the speed and power of SIMD. These are Shadow Casting application.


The first demo is ShadowCast2D, you can download the demo [here](https://github.com/Johnnyg63/ShadowCasting2D_NOSIMD). This Shadow Caster was created by OneLoneCoder, a long time ago, and it is an amazing shadow caster application, beautifully written to be honest. You can watch the video [here](https://www.youtube.com/watch?v=fc3nnG2CG8U&t=7s)

The second demo is ShadowCast2D_SIMD, you can download the demo [here](https://github.com/Johnnyg63/ShadowCasting2D_SIMD). This is the exact same project as ShadowCast2D except the draw routines have been replaced with SIMD methods.

The below images compare the differences in frame rate. As stated int [What is SIMD / NEON](https://github.com/Johnnyg63/OLCPGEMobileVisualStudio/wiki/What-is-SIMD-NEON%3F) section “Frame Rate should not be used as an indication of how fast your game is running…” 


But for our comparison we are going to use it anyway 🤦‍♂️

## Comparisons

**ShadowCast2D Debug (14 Fps):**

![image](https://github.com/user-attachments/assets/82ee0cf0-120a-4b82-8f98-4aaa1f09052f)

**ShadowCast2D_SIMD Debug (38 Fps):**

![image](https://github.com/user-attachments/assets/0f3126a7-422f-4bf8-89bd-e77b830e6983)


**ShadowCast2D Release (123 Fps)**


![image](https://github.com/user-attachments/assets/07c684f9-7fb7-41d6-af10-8a7ccc318734)


**ShadowCast2D_SIMD Release (193 Fps)**

![image](https://github.com/user-attachments/assets/71328c67-b043-47dd-aac6-a669892e5f2d)


## So what was changed?
In the above comparisons we see a mark increase in performance when the SIMD methods are been executed. So, what did we change?


Only a few methods were updated in the ShadowCast2D_SIMD for this to work, and yes it was a simple change.


In the ShadowCast2D_SIMD.cpp file we changed:
```c++
DrawSprite(fSourceX - 255, fSourceY - 255, sprLightCast); 
// To:
DrawSprite_SIMD(fSourceX - 255, fSourceY - 255, sprLightCast);


FillTriangle (…);
// To:
FillTriangle_SIMD(…);

FillRect(…);
// To:
FillRect_SIMD(…);

FillCircle(…);
// To:
FillCircle_SIMD(…);

```

_**And that’s it, job done.**_

### Important Note:
_There are advance options for SIMD that can be enabled at the sprite level to improve performance. These are explained below in the “A Little More Technical” section._

_One such option is to enable `Store Sub Sprite`, do not use this option with Shadow Casting, unless you have a few GBs of RAM to spare._


### "But Johnngy we want it faster..."
_You would think you would be happy with that, ok yes, let make if faster!!!_

![image](https://github.com/user-attachments/assets/c1ec3f75-861c-4804-ae1a-325a97cba60a)

Ok let’s use the DrawMergeSprite_SIMD:


Replace this code in the ShadowCast2D_SIMD project:


![image](https://github.com/user-attachments/assets/62b6815f-ea0c-4813-838b-cd650dd00da8)


With


![image](https://github.com/user-attachments/assets/a17be079-bd76-4920-ae71-582b81d2555d)


And run it in release mode.

**ShadowCast2D_SIMD Release with DrawMergeSprite_SIMD (259 Fps)**

![image](https://github.com/user-attachments/assets/f36fe2ff-5465-45ca-90ee-978773014d5d)


Have fun playing around with it, there are other ways this can be optimised more.

Change the Int Main:

![image](https://github.com/user-attachments/assets/54758c46-7d47-4edc-8bfc-a8f9416d80c9)

to

![image](https://github.com/user-attachments/assets/5c526506-97b0-4441-ad82-6b1412d91387)


**ShadowCast2D_SIMD Release with DrawMergeSprite_SIMD  640*480 (294 Fps)**

![image](https://github.com/user-attachments/assets/9c174485-d3aa-4616-8e04-01ec957a3488)

Now change int main on both projects to:

![image](https://github.com/user-attachments/assets/7dfccc46-9c5e-443a-b306-604b1bb911aa)


**ShadowCast2D Release 1280*960 (8 Fps)**

![image](https://github.com/user-attachments/assets/4a27b602-a152-4687-829b-1cc462d6c824)


ShadowCast2D_SIMD Release 1280*960 (92 Fps)

![image](https://github.com/user-attachments/assets/4a7d000e-925d-4f29-b9e6-4ee477f6e1a1)

As stated earlier, SIMD does not always increase the speed of your application, it is more likely to stabilize your frame rate. In the example above we see the frame rate drop from 123 Fps to 8 Fps for the ShadowCast2D, while SIMD dropped from a whopping 259Fps to 92Fps. You have still 60Fps to play with before user experience is impacted.

Also remember this is Shadow Casting! 

Shadow Casting places your application under tremendous pressure, remember the days when you could disable “Shadows” on your game to improve speed? Well, these days this option is still there, it just it is automatic now 😊






