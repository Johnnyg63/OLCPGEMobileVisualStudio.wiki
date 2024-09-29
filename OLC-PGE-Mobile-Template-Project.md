# Overview
This wiki gives a full overview of every function and method used in the OLC PGE Mobile 2.0.

Each function and method within the `olcPixelGameEngine_Mobile.cpp` will have a link back to this page, so that the developer can access more information on what the function/method does. <TODO> Add more verbiage

## `main.cpp`
This is the main entry point for any application that uses 'olcPixelGameEngine_Mobile.cpp'. It is from this class you start and create all our your amazing PGE mobile games. 

### Header:


### Class
To ensure proper cross platform support between Android and iOS keep the class name as PGE_Mobile, This will ensure the iOS can launch the engine correctly, if you change it make the required changes in <TODO: Link> GameViewController.mm in the iOS app to suit.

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

**Please Note**: Although this is considered to be the main entry point, under the hood it is not, the main entry point comes from the phone OS and is used to start up all the threads, memory, smart pointers etc in order for the PGE Engine to start up. The reason we state that main.cpp is the main entry point is to allow cross compatibility with the OLC PGE 2.0 engine for Windows, MAC, Linux, PlayStation and the list goes on. 

### test 1

## olcPixelGameEngine_Mobile.cpp

### test 2

## see2noen.cpp

### test 3