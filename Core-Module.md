# Data

## Enums

### Keys
```c
enum {
    /* Numbers */
    KEY_0, KEY_1, ..., KEY_9,

    /* Letters */
    KEY_A, KEY_B, ..., KEY_Z,

    /* Arrow Keys */
    KEY_UP, KEY_DOWN, KEY_LEFT, KEY_RIGHT
 
    /* Others */
    KEY_BKSP, KEY_TAB, KEY_RETURN, KEY_ESC, KEY_SPACE
};
```

### Log Levels
These are the levels used by the logging system from lowest to highest priority.
```c
enum {
    LOG_LEVEL_TRACE,  // For logging everything going on in your game.
    LOG_LEVEL_DEBUG,  // For the age old debugging technique.
    LOG_LEVEL_INFO,   // For... information?
    LOG_LEVEL_WARN,   // Warning.
    LOG_LEVEL_ERROR,  // Errors.
    LOG_LEVEL_FATAL,  // Errors!
    LOG_LEVEL_NONE    // Disables logging.
};
```

## Structs

### Color
A tuple of unsigned 8-bit integers that represent color.
```c
typedef struct {
    uint8_t r, g, b, a;
} Color;
```

# Functions

## Logging

### Console Log
Functions almost identical to `printf()`, but they also print out a timestamp, file, and line number for convenience. Does nothing if the log level is set too high.
```c
void logTrace(const char* fmt, ...);
void logDebug(const char* fmt, ...);
void logInfo(const char* fmt, ...);
void logWarn(const char* fmt, ...);
void logError(const char* fmt, ...);
void logFatal(const char* fmt, ...);
```

### Set Log Level
Set the log level using the given `level` enum (see above). `LOG_LEVEL_TRACE` is the lowest level and allows all logging. `LOG_LEVEL_NONE` is the highest level and hides all logging. Harrylib calls logTrace for each of it's function calls as a debugging convenience, this can be hidden by setting the log level to `LOG_LEVEL_DEBUG` or higher.
```c
void setLogLevel(int level);
```
## Windowing

### Open Window
Takes the `width`, `height`, and `title` of the window and creates the window while also setting up the rest of the core library. Returns true if successful, returns false if there was an error. Errors should be logged to the console.
```c
bool openWindow(uint32_t width, uint32_t height, const char* title);
```

### Close Window
Closes the window and quits the library.
```c
void closeWindow(void);
```

### Window Should Close
Returns true of the window close event has been triggered, otherwise returns false.
```c
bool windowShouldClose(void);
```

## Input

### Poll Events
Polls for events and updates the internal input state. _Intended to be the first function call of the game loop._
```c
void pollEvents(void);
```

### Key Pressing
Functions takes a `key` enum (see above) and returns true if the condition is met.
```c
bool isKeyDown(uint32_t key);       // Key is down on the current frame.
bool isKeyPressed(uint32_t key);    // Key is down on the current frame and was up on the previous frame.
bool isKeyUp(uint32_t key);         // Key is up on the current frame.
bool isKeyReleased(uint32_t key);   // Key is up on the current frame and was down on the previous frame.
```

## Drawing Basics

### Begin Drawing
Call before the other draw calls in the game loop. Currently does nothing.
```c
void beginDrawing(void);
```

### End Drawing
Call after the other draw calls in the game loop. Updates the window and also handles keeping the game at it's target FPS. _Intended to be the final function call in the game loop._
```c
void endDrawing(void);
```
### Clear Window
Clears the entire screen with the specified `color`.
```c
void clearWindow(Color color);
```

### Set Draw Scale
Takes an unsigned integer `x` and `y` and scales the drawings inside the window by this amount. Useful for pixel art games that need to blow up a lower resolution. Assumed to scale using nearest neighbor, but this is untested.
```c
bool setDrawScale(uint32_t x, uint32_t y);
```

## Time Utility

### Get Delta Time
uint64_t getDeltaTime(void);

### Get Frames per Second
Returns an
uint32_t getFPS(void);