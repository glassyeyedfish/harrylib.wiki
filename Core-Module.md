# Core Documentation
Heavy work in progress.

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
    LOG_LEVEL_DEBUG,  // For quick debug messages.
    LOG_LEVEL_INFO,   // For... information?
    LOG_LEVEL_WARN,   // Warning.
    LOG_LEVEL_ERROR,  // Errors.
    LOG_LEVEL_FATAL,  // Errors!
    LOG_LEVEL_NONE    // Disables logging.
};
```

## Structs

### Window
The single window used for rendering.
```c
typedef struct {
    SDL_Window* window
    SDL_Renderer* renderer
} Window;
```

### Texture
Used to store texture data.
```c
typedef struct {
    SDL_Texture* texture;
} Texture;
```