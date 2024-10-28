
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





