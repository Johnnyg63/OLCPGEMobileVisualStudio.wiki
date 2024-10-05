# Overview
This wiki gives a full overview of every function and method used in the OLC PGE Mobile 2.0.

Each function and method within the `olcPixelGameEngine_Mobile.cpp` will have a link back to this page, so that the developer can access more information on what the function/method does. <TODO> Add more verbiage

## `main.cpp`
This is the main entry point for any application that uses 'olcPixelGameEngine_Mobile.cpp'. It is from this class you start and create all our your amazing PGE mobile games. 

### Header:


### Class
To ensure proper cross platform support between Android and iOS it is recommended to keep the class name as PGE_Mobile, This will ensure the iOS can launch the engine correctly, if you change it make the required changes in <TODO: Link> GameViewController.mm in the iOS app to suit.

In order for the 

```C++
class PGE_Mobile : public olc::PixelGameEngine {

public:

    PGE_Mobile() {
        sAppName = "Android/iOS Demo";
    }

}
```

## Entry points

There are two **entry points** for Android and iOS respectfully. in order to maintain cross platform compatibility the entry points for both operating systems are different, as both Operation Systems work completely different. 

The good news is once you have your entry point setup correctly, as detailed below, everything after this is the same for both Operating Systems. 

_We like to keep things super simple here at the One Lone Coder Community_


***
**Android:**

* `#if defined (__ANDROID__)` _**Complier Talk**_ Tells the complier to use this block of code to for Android Devices

```C++
#if defined (__ANDROID__)
/*
* Code stuff
*/

#endif //__ANDROID__
```

* `void Android_main()` this is the main entry point of a native application
* It runs in its own thread, with its own event loop for receiving input events and doing other things.
* This is now what drives the engine, the thread is controlled from the OS

```C++
void android_main(struct android_app* initialstate) {
/*
* Code stuff
*/
}
```

* `struct android_app* initialstate` initalstate allows you to make some more edits to your app before the PGE Engine starts
* Recommended just to leave it at its defaults, but change it at your own risk
* to access the Android directly in your code `android_app* pMyAndroid = this->pOsEngine.app;`

```C++
void android_main(struct android_app* initialstate) {
/*
* initialstate stuff
* <TODO> : Create a section for explaining intialstate
*/
}

```
* `PGE_Mobile demo` class instantiation, starts up the PGE Engine
* `demo.Construct(1280, 720, 2, 2, true, false, false);`  Note it is best to use HD(1280, 720, ? X ? pixel, Fullscreen = true) the engine can scale this best for all screen sizes, without affecting performance... well it will have a very small affect, it will depend on your pixel size. **Note: cohesion is currently not working.**
* `demo.Start();` Start the application

```C++
 PGE_Mobile demo;
 demo.Construct(1280, 720, 2, 2, true, false, false);
 demo.Start(); // Lets get the party started
```

* **Example:**
```C++
#if defined (__ANDROID__)

void android_main(struct android_app* initialstate) {

    PGE_Mobile demo;

    demo.Construct(1280, 720, 2, 2, true, false, false);

    demo.Start(); // Lets get the party started

}

#endif

``` 

***

**iOS**
```C++

#if defined(__APPLE__)

/*
* The is the calling point from the iOS Objective C, called during the startup of your application
* Use the objects definded in IOSNativeApp to pass data to the Objective C
* By Default you must at minmum pass the game construct vars, pIOSNatvieApp->SetPGEConstruct
*
* iOS runs in its own threads, with its own
* event loop for receiving input events and doing other things.
* This is now what drives the engine, the thread is controlled from the OS
*/
int ios_main(IOSNativeApp* pIOSNatvieApp)
{
    // The iOS will instance your app differnetly to how Android does it
    // In the iOS it will automatically create the required classes and pointers
    // to get the PGE up and running successfull.

    // IMPORTANT: You must set your class name to PGE_Mobile (see above) always for iOS
    // Don't worry it will not conflict with any other apps that use the same base class name of PGE_Mobile
    // I got your back

    // Finally just like the Android you can access any avialble OS options using pIOSNatvieApp
    // Please note options will NOT be the same across both platforms
    // It is best to use the build in functions for File handling, Mouse/Touch events, Key events, Joypad etc

    //
    // To access the iOS directly in your code
    // auto* pMyApple = this->pOsEngine.app;
    //

    /*
        Note it is best to use HD(0, 0, ? X ? pixel, Fullscreen = true) the engine can scale this best for all screen sizes,
        without affecting performance... well it will have a very small affect, it will depend on your pixel size
        Note: cohesion is currently not working
        Note: It is best to set maintain_aspect_ratio to false, Fullscreen to true and use the olcPGEX_TransformView.h to manage your world-view
        in short iOS does not want to play nice, the screen ratios and renta displays make maintaining a full screen with aspect radio a pain to manage
    */
    pIOSNatvieApp->SetPGEConstruct(0, 0, 2, 2, true, true, false);


    // We now need to return SUCCESS or FAILURE to get the party stated!!!!
    return EXIT_SUCCESS;
}

#endif

```


**Please Note**: Although this is considered to be the main entry point, under the hood it is not, the main entry point comes from the phone OS and is used to start up all the threads, memory, smart pointers etc in order for the PGE Engine to start up. The reason we state that main.cpp is the main entry point is to allow cross compatibility with the OLC PGE 2.0 engine for Windows, MAC, Linux, PlayStation and the list goes on. 

### test 1

## olcPixelGameEngine_Mobile.cpp

### test 2

## see2noen.cpp

### test 3